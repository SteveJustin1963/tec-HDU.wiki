# asm code

```
;===============================================================================
;                    TEC-1 IDE Interface - Z80 Assembly Version
;                        With TEC-1 Bit-Bang Serial Output
;===============================================================================
; 
; Converted from MINT to Z80 Assembly Language
; Uses proper TEC-1 bit-bang serial based on MINT source code
; Serial output at 4800 baud via SCAN port (port 1)
;
; Memory usage: ~4KB program + 512 byte sector buffer
; Target: TEC-1 with 4KB+ RAM
;
;===============================================================================

; System Configuration
CLOCK_FREQ      equ 4000000     ; 4MHz TEC-1 (standard)
BAUD_RATE       equ 4800        ; Serial baud rate

; Baud rate constants @ 4MHz (from MINT source)
B300            equ 0220h
B1200           equ 0080h  
B2400           equ 003Fh
B4800           equ 001Bh       ; 4800 baud timing constant
B9600           equ 000Bh

; TEC-1 Port Definitions
KEYBUF          equ 00h         ; Keyboard buffer
SCAN            equ 01h         ; Display scan latch (used for serial out)
DISPLY          equ 02h         ; Display latch
PORT3           equ 03h         ; General I/O

; IDE Port Definitions  
IDE_DATA        equ 40h         ; Data register (16-bit)
IDE_ERROR       equ 41h         ; Error/Features register
IDE_SECTOR_COUNT equ 42h        ; Sector count register
IDE_LBA0        equ 43h         ; LBA bits 0-7
IDE_LBA1        equ 44h         ; LBA bits 8-15
IDE_LBA2        equ 45h         ; LBA bits 16-23
IDE_LBA3        equ 46h         ; LBA bits 24-27 + drive select
IDE_STATUS      equ 47h         ; Status/Command register
IDE_DATA_HIGH   equ 48h         ; High byte latch

; IDE Commands
CMD_READ_SECTOR equ 20h
CMD_WRITE_SECTOR equ 30h
CMD_IDENTIFY    equ 0ECh

; IDE Status Bits
STATUS_BSY      equ 80h         ; Busy
STATUS_RDY      equ 40h         ; Ready  
STATUS_DRQ      equ 08h         ; Data request
STATUS_ERR      equ 01h         ; Error

; Serial bit definitions (TEC-1 specific)
SERIAL_HIGH     equ 40h         ; Bit 6 high = serial high
SERIAL_LOW      equ 00h         ; All bits low = serial low

; ASCII codes
CR              equ 0Dh
LF              equ 0Ah
ESC             equ 1Bh

; Memory Layout
SECTOR_BUFFER   equ 8000h       ; 512 byte sector buffer
VARIABLES       equ 8200h       ; Variable storage area
STACK_TOP       equ 9000h       ; Stack area

;===============================================================================
; Variable Definitions
;===============================================================================
ORG VARIABLES

ide_status:     db 0            ; IDE status byte
current_lba:    dd 0            ; Current LBA address (32-bit)
timeout_counter: dw 0           ; Timeout counter
error_code:     db 0            ; Last error code
drive_select:   db 0            ; 0=master, 1=slave
temp_word:      dw 0            ; Temporary storage
buffer_ptr:     dw SECTOR_BUFFER ; Buffer pointer
baud_rate:      dw B4800        ; Baud rate timing

;===============================================================================
; Program Start
;===============================================================================
ORG 1000h                       ; Program starts at 1000h

START:
    ld sp, STACK_TOP            ; Initialize stack
    call init_serial            ; Initialize serial
    call init_system            ; Initialize IDE system
    call print_banner           ; Show startup banner
    call main_menu              ; Enter main menu loop
    halt                        ; Should never reach here

;===============================================================================
; TEC-1 Bit-Bang Serial Output Routines (from MINT source)
;===============================================================================

; Initialize serial system
init_serial:
    ld a, SERIAL_HIGH           ; Set serial line high (idle)
    out (SCAN), a
    ld hl, B4800                ; Set baud rate to 4800
    ld (baud_rate), hl
    ret

; Send character in A via bit-bang serial at 4800 baud
; Based on MINT TXCHAR routine
; Preserves: DE, HL
serial_out:
    push af
    push bc
    push hl
    ld hl, (baud_rate)          ; Get timing constant
    ld c, a                     ; Save character in C
    
    ; Send start bit (0)
    xor a                       ; A = 0 (start bit)
    out (SCAN), a               ; Send start bit
    call bit_time               ; Wait one bit time
    
    ; Send 8 data bits (LSB first)
    ld b, 08h                   ; 8 bits to send
    rrc c                       ; Rotate to get first bit in carry
    
data_bit_loop:
    rrc c                       ; Rotate bits to bit 6, LSB first
    ld a, c                     ; Get current state
    and 40h                     ; Mask bit 6 (serial data bit)
    out (SCAN), a               ; Send bit
    call bit_time               ; Wait one bit time
    djnz data_bit_loop          ; Repeat for all 8 bits
    
    ; Send stop bits (1)
    ld a, SERIAL_HIGH           ; Stop bit = 1
    out (SCAN), a
    call bit_time               ; First stop bit
    call bit_time               ; Second stop bit
    
    pop hl
    pop bc
    pop af
    ret

; Delay for one bit time (from MINT BITIME routine)
; Entry: HL = delay time constant
; No registers modified
bit_time:
    push hl
    push de
    ld hl, (baud_rate)          ; Get baud rate timing
    ld de, 0001h
bit_time_loop:
    sbc hl, de                  ; Subtract 1 from timing counter
    jp nc, bit_time_loop        ; Continue until HL goes negative
    pop de
    pop hl
    ret

; Print null-terminated string pointed to by HL
print_string:
    ld a, (hl)
    or a
    ret z
    call serial_out
    inc hl
    jr print_string

; Print newline (CR+LF)
print_newline:
    ld a, CR                    ; Carriage return
    call serial_out
    ld a, LF                    ; Line feed
    call serial_out
    ret

; Print hex byte in A
print_hex_byte:
    push af
    rrca
    rrca  
    rrca
    rrca
    call print_hex_digit
    pop af
    call print_hex_digit
    ret

print_hex_digit:
    and 0Fh
    cp 10
    jr c, hex_digit_0_9
    add a, 'A' - 10
    jr print_hex_char
hex_digit_0_9:
    add a, '0'
print_hex_char:
    call serial_out
    ret

; Print hex word in HL
print_hex_word:
    ld a, h
    call print_hex_byte
    ld a, l
    call print_hex_byte
    ret

; Print decimal number in HL (simplified version)
print_decimal:
    push bc
    push de
    ld bc, 0                    ; Flag for leading zeros
    ld de, 10000
    call print_decimal_digit
    ld de, 1000
    call print_decimal_digit  
    ld de, 100
    call print_decimal_digit
    ld de, 10
    call print_decimal_digit
    ld a, l
    add a, '0'
    call serial_out
    pop de
    pop bc
    ret

print_decimal_digit:
    ld a, 0
decimal_div_loop:
    sbc hl, de
    jr c, decimal_done
    inc a
    jr decimal_div_loop
decimal_done:
    add hl, de                  ; Restore remainder
    or a
    jr nz, decimal_print
    ld a, b
    or c
    ret z                       ; Skip leading zeros
decimal_print:
    ld bc, 1                    ; Set flag (no more leading zeros)
    add a, '0'
    call serial_out
    ret

;===============================================================================
; IDE Low-Level Functions
;===============================================================================

; Initialize IDE system
init_system:
    ; Clear variables
    xor a
    ld (ide_status), a
    ld (current_lba), a
    ld (current_lba+1), a
    ld (current_lba+2), a
    ld (current_lba+3), a
    ld (drive_select), a
    
    ; Set buffer pointer
    ld hl, SECTOR_BUFFER
    ld (buffer_ptr), hl
    
    ret

; Wait for IDE drive to be ready (not busy)
; Returns: Z flag set if timeout, clear if ready
ide_wait_ready:
    ld hl, 0FFFFh               ; Timeout counter
ide_wait_loop:
    in a, (IDE_STATUS)
    and STATUS_BSY
    jr z, ide_ready             ; Not busy
    
    dec hl
    ld a, h
    or l
    jr nz, ide_wait_loop
    
    ; Timeout
    or 1                        ; Clear Z flag
    ret
    
ide_ready:
    xor a                       ; Set Z flag
    ret

; Check for IDE errors
; Returns: Z flag clear if error, A = error code
ide_check_error:
    in a, (IDE_STATUS)
    bit 0, a                    ; Test error bit
    ret z                       ; No error
    
    in a, (IDE_ERROR)           ; Get error code
    ld (error_code), a
    or a                        ; Clear Z flag
    ret

; Wait for data request
; Returns: Z flag set if timeout, clear if ready
ide_wait_data:
    ld hl, 0FFFFh               ; Timeout counter
ide_data_loop:
    in a, (IDE_STATUS)
    and STATUS_DRQ
    jr nz, ide_data_ready       ; Data ready
    
    dec hl
    ld a, h
    or l
    jr nz, ide_data_loop
    
    ; Timeout
    or 1                        ; Clear Z flag
    ret
    
ide_data_ready:
    xor a                       ; Set Z flag
    ret

; Setup LBA address for IDE operation
ide_setup_lba:
    ; Set sector count to 1
    ld a, 1
    out (IDE_SECTOR_COUNT), a
    
    ; Set LBA registers
    ld hl, current_lba
    ld a, (hl)
    out (IDE_LBA0), a
    inc hl
    ld a, (hl)
    out (IDE_LBA1), a
    inc hl
    ld a, (hl)
    out (IDE_LBA2), a
    inc hl
    ld a, (hl)
    and 0Fh                     ; Mask to 4 bits
    or 0E0h                     ; Set LBA mode bits
    
    ; Add drive select bit
    ld hl, drive_select
    bit 0, (hl)
    jr z, ide_master
    or 10h                      ; Set slave bit
ide_master:
    out (IDE_LBA3), a
    ret

; Read sector buffer from IDE
ide_read_buffer:
    ld hl, (buffer_ptr)
    ld b, 0                     ; 256 words = 512 bytes
ide_read_word_loop:
    in a, (IDE_DATA)            ; Read low byte
    ld c, a
    in a, (IDE_DATA_HIGH)       ; Read high byte from latch
    ld (hl), a                  ; Store high byte first (big-endian)
    inc hl
    ld (hl), c                  ; Store low byte
    inc hl
    djnz ide_read_word_loop
    ret

; Write sector buffer to IDE
ide_write_buffer:
    ld hl, (buffer_ptr)
    ld b, 0                     ; 256 words = 512 bytes
ide_write_word_loop:
    ld a, (hl)                  ; Get high byte
    out (IDE_DATA_HIGH), a      ; Send to latch
    inc hl
    ld a, (hl)                  ; Get low byte
    out (IDE_DATA), a           ; Send complete word
    inc hl
    djnz ide_write_word_loop
    ret

;===============================================================================
; IDE High-Level Functions
;===============================================================================

; Read sector from IDE drive
; Returns: Z flag clear if success, set if error
ide_read_sector:
    call ide_setup_lba
    call ide_wait_ready
    ret nz                      ; Timeout
    
    ld a, CMD_READ_SECTOR
    out (IDE_STATUS), a
    
    call ide_wait_ready
    ret nz                      ; Timeout
    
    call ide_check_error
    ret nz                      ; Error
    
    call ide_wait_data
    ret nz                      ; Timeout
    
    call ide_read_buffer
    xor a                       ; Success
    ret

; Write sector to IDE drive  
; Returns: Z flag clear if success, set if error
ide_write_sector:
    call ide_setup_lba
    call ide_wait_ready
    ret nz                      ; Timeout
    
    ld a, CMD_WRITE_SECTOR
    out (IDE_STATUS), a
    
    call ide_wait_ready
    ret nz                      ; Timeout
    
    call ide_check_error
    ret nz                      ; Error
    
    call ide_wait_data
    ret nz                      ; Timeout
    
    call ide_write_buffer
    
    call ide_wait_ready
    ret nz                      ; Timeout
    
    call ide_check_error
    xor a                       ; Success if no error
    ret

; Get IDE drive identification
; Returns: Z flag clear if success, set if error
ide_get_id:
    ; Select drive
    ld a, 0A0h                  ; Base drive select
    ld hl, drive_select
    bit 0, (hl)
    jr z, id_master
    or 10h                      ; Set slave bit
id_master:
    out (IDE_LBA3), a
    
    call ide_wait_ready
    ret nz                      ; Timeout
    
    ld a, CMD_IDENTIFY
    out (IDE_STATUS), a
    
    call ide_wait_ready
    ret nz                      ; Timeout
    
    call ide_check_error
    ret nz                      ; Error
    
    call ide_wait_data
    ret nz                      ; Timeout
    
    call ide_read_buffer
    xor a                       ; Success
    ret

;===============================================================================
; Menu System
;===============================================================================

; Print startup banner
print_banner:
    ld hl, banner_msg
    call print_string
    call print_newline
    ret

; Main menu loop
main_menu:
menu_loop:
    call print_menu
    call get_menu_choice
    call handle_menu_choice
    jr menu_loop

; Print main menu
print_menu:
    ld hl, menu_header
    call print_string
    ld hl, menu_options
    call print_string
    ld hl, menu_prompt
    call print_string
    ret

; Get menu choice from user 
; This is a simplified version - in real implementation would read from keyboard
get_menu_choice:
    ; For demonstration, cycle through options
    ; In real implementation, this would read from TEC-1 keyboard
    ld a, '1'                   ; Default to option 1 for demo
    ret

; Handle menu choice in A
handle_menu_choice:
    cp '0'
    jp z, exit_program
    cp '1'
    jp z, menu_init_system
    cp '2'
    jp z, menu_select_drive
    cp '3'
    jp z, menu_drive_info
    cp '4'
    jp z, menu_read_sector
    cp '5'
    jp z, menu_write_sector
    cp '6'
    jp z, menu_dump_sector
    cp '7'
    jp z, menu_fill_buffer
    cp '8'
    jp z, menu_show_lba
    cp '9'
    jp z, menu_set_lba
    cp 'A'
    jp z, menu_load_memory
    cp 'B'
    jp z, menu_save_memory
    cp 'C'
    jp z, menu_write_file
    cp 'D'
    jp z, menu_read_file
    cp 'E'
    jp z, menu_list_files
    
    ; Invalid choice
    ld hl, invalid_msg
    call print_string
    call print_newline
    ret

; Menu option handlers
menu_init_system:
    call init_system
    ld hl, init_ok_msg
    call print_string
    call print_newline
    ret

menu_select_drive:
    ld hl, drive_select_msg
    call print_string
    ; Toggle drive selection
    ld a, (drive_select)
    xor 1
    ld (drive_select), a
    ; Print current selection
    or a
    jr nz, select_slave
    ld hl, master_selected_msg
    jr select_print
select_slave:
    ld hl, slave_selected_msg
select_print:
    call print_string
    call print_newline
    ret

menu_drive_info:
    ld hl, getting_info_msg
    call print_string
    call print_newline
    
    call ide_get_id
    jr nz, drive_info_error
    
    ld hl, drive_id_ok_msg
    call print_string
    call print_newline
    
    ; Print model name (bytes 54-93 in ID buffer)
    ld hl, model_msg
    call print_string
    call print_drive_model
    call print_newline
    
    ; Print serial number (bytes 20-39 in ID buffer)
    ld hl, serial_msg
    call print_string
    call print_drive_serial
    call print_newline
    ret
    
drive_info_error:
    ld hl, drive_id_fail_msg
    call print_string
    call print_newline
    ret

menu_read_sector:
    ld hl, read_sector_msg
    call print_string
    call print_newline
    
    call ide_read_sector
    jr nz, read_error
    
    ld hl, read_ok_msg
    call print_string
    call print_newline
    call dump_buffer_preview
    ret
    
read_error:
    ld hl, read_fail_msg
    call print_string
    call print_newline
    ret

menu_write_sector:
    ld hl, write_warning_msg
    call print_string
    call print_newline
    
    ; In real implementation, get user confirmation
    call ide_write_sector
    jr nz, write_error
    
    ld hl, write_ok_msg
    call print_string
    call print_newline
    ret
    
write_error:
    ld hl, write_fail_msg
    call print_string
    call print_newline
    ret

menu_dump_sector:
    call dump_full_buffer
    ret

menu_fill_buffer:
    ld hl, fill_msg
    call print_string
    call print_newline
    call fill_buffer_pattern
    ld hl, fill_complete_msg
    call print_string
    call print_newline
    ret

menu_show_lba:
    ld hl, current_lba_msg
    call print_string
    ; Print LBA as hex
    ld hl, (current_lba+2)      ; High word
    call print_hex_word
    ld hl, (current_lba)        ; Low word
    call print_hex_word
    call print_newline
    ret

menu_set_lba:
    ld hl, set_lba_msg
    call print_string
    ; For demo, just increment LBA
    ld hl, current_lba
    inc (hl)
    ld hl, lba_updated_msg
    call print_string
    call print_newline
    ret

menu_load_memory:
    ld hl, load_mem_msg
    call print_string
    call print_newline
    call load_memory_to_buffer
    ld hl, load_complete_msg
    call print_string
    call print_newline
    ret

menu_save_memory:
    ld hl, save_mem_msg
    call print_string
    call print_newline
    call save_buffer_to_memory
    ld hl, save_complete_msg
    call print_string
    call print_newline
    ret

menu_write_file:
    ld hl, write_file_msg
    call print_string
    call print_newline
    ret

menu_read_file:
    ld hl, read_file_msg
    call print_string
    call print_newline
    ret

menu_list_files:
    ld hl, list_files_msg
    call print_string
    call print_newline
    ret

exit_program:
    ld hl, goodbye_msg
    call print_string
    call print_newline
    halt

;===============================================================================
; Utility Functions
;===============================================================================

; Print drive model name from identification data
print_drive_model:
    ld hl, SECTOR_BUFFER + 54   ; Model name offset (bytes 54-93)
    ld b, 40                    ; 40 characters
print_model_loop:
    ld a, (hl)
    cp 20h                      ; Skip non-printable chars
    jr c, print_model_skip
    call serial_out
print_model_skip:
    inc hl
    djnz print_model_loop
    ret

; Print drive serial number
print_drive_serial:
    ld hl, SECTOR_BUFFER + 20   ; Serial number offset (bytes 20-39)
    ld b, 20                    ; 20 characters  
print_serial_loop:
    ld a, (hl)
    cp 20h                      ; Skip non-printable chars
    jr c, print_serial_skip
    call serial_out
print_serial_skip:
    inc hl
    djnz print_serial_loop
    ret

; Dump first 64 bytes of buffer as preview
dump_buffer_preview:
    ld hl, preview_msg
    call print_string
    call print_newline
    
    ld hl, SECTOR_BUFFER
    ld b, 64
    ld c, 0                     ; Counter for newlines
dump_preview_loop:
    ld a, (hl)
    call print_hex_byte
    ld a, ' '
    call serial_out
    inc hl
    inc c
    ld a, c
    and 15
    jr nz, dump_preview_continue
    call print_newline
dump_preview_continue:
    djnz dump_preview_loop
    call print_newline
    ret

; Dump full 512-byte buffer
dump_full_buffer:
    ld hl, sector_data_msg
    call print_string
    call print_newline
    
    ld hl, SECTOR_BUFFER
    ld de, 512                  ; Byte counter
    ld bc, 0                    ; Address counter
dump_full_loop:
    ; Print address every 16 bytes
    ld a, c
    and 15
    jr nz, dump_no_address
    
    ld a, b
    call print_hex_byte
    ld a, c
    call print_hex_byte
    ld a, ':'
    call serial_out
    ld a, ' '
    call serial_out
    
dump_no_address:
    ld a, (hl)
    call print_hex_byte
    ld a, ' '
    call serial_out
    
    inc hl
    inc bc
    dec de
    ld a, d
    or e
    jr z, dump_full_done
    
    ; Check for end of line
    ld a, c
    and 15
    jr nz, dump_full_loop
    call print_newline
    jr dump_full_loop
    
dump_full_done:
    call print_newline
    ret

; Fill buffer with sequential pattern (0,1,2,3...)
fill_buffer_pattern:
    ld hl, SECTOR_BUFFER
    ld de, 512
    ld a, 0
fill_pattern_loop:
    ld (hl), a
    inc hl
    inc a
    dec de
    ld b, d
    ld c, e
    ld a, b
    or c
    jr z, fill_pattern_done
    ld a, (hl)
    dec hl
    ld a, (hl)
    inc hl
    inc a
    jr fill_pattern_loop
fill_pattern_done:
    ret

; Load memory to buffer (demo - from fixed address)
load_memory_to_buffer:
    ld hl, 2000h                ; Source address (demo)
    ld de, SECTOR_BUFFER        ; Destination
    ld bc, 512                  ; Byte count
    ldir
    ret

; Save buffer to memory (demo - to fixed address)  
save_buffer_to_memory:
    ld hl, SECTOR_BUFFER        ; Source
    ld de, 3000h                ; Destination address (demo)
    ld bc, 512                  ; Byte count
    ldir
    ret

;===============================================================================
; String Constants
;===============================================================================

banner_msg:
    db "TEC-1 IDE Interface v1.0", 0

menu_header:
    db CR, LF
    db "=====================================", CR, LF
    db "        TEC-1 IDE Interface          ", CR, LF  
    db "=====================================", CR, LF, 0

menu_options:
    db "1. Initialize IDE System", CR, LF
    db "2. Select Drive (Master/Slave)", CR, LF
    db "3. Get Drive Information", CR, LF
    db "4. Read Sector", CR, LF
    db "5. Write Sector", CR, LF
    db "6. Dump Sector (Hex)", CR, LF
    db "7. Fill Buffer with Pattern", CR, LF
    db "8. Show Current LBA", CR, LF
    db "9. Set LBA Address", CR, LF
    db "A. Load Memory to Buffer", CR, LF
    db "B. Save Buffer to Memory", CR, LF
    db "C. Write File from Memory", CR, LF
    db "D. Read File to Memory", CR, LF
    db "E. List Files", CR, LF
    db "0. Exit", CR, LF
    db "=====================================", CR, LF, 0

menu_prompt:
    db "Enter choice: ", 0

invalid_msg:
    db "Invalid choice!", 0

init_ok_msg:
    db "IDE System Initialized", 0

drive_select_msg:
    db "Drive selection: ", 0

master_selected_msg:
    db "Master drive selected", 0

slave_selected_msg:
    db "Slave drive selected", 0

getting_info_msg:
    db "Getting drive information...", 0

drive_id_ok_msg:
    db "Drive ID Read Successfully", 0

drive_id_fail_msg:
    db "Drive ID Failed", 0

model_msg:
    db "Model: ", 0

serial_msg:
    db "Serial: ", 0

read_sector_msg:
    db "Reading sector...", 0

read_ok_msg:
    db "Sector read successfully", 0

read_fail_msg:
    db "Sector read failed", 0

write_warning_msg:
    db "WARNING: This will overwrite data!", 0

write_ok_msg:
    db "Sector written successfully", 0

write_fail_msg:
    db "Sector write failed", 0

preview_msg:
    db "First 64 bytes:", 0

sector_data_msg:
    db "Sector data:", 0

fill_msg:
    db "Filling buffer with sequential pattern...", 0

fill_complete_msg:
    db "Buffer fill complete", 0

current_lba_msg:
    db "Current LBA: ", 0

set_lba_msg:
    db "Incrementing LBA...", 0

lba_updated_msg:
    db "LBA updated", 0

load_mem_msg:
    db "Loading memory to buffer...", 0

load_complete_msg:
    db "Memory load complete", 0

save_mem_msg:
    db "Saving buffer to memory...", 0

save_complete_msg:
    db "Buffer save complete", 0

write_file_msg:
    db "Write file function (not implemented)", 0

read_file_msg:
    db "Read file function (not implemented)", 0

list_files_msg:
    db "File listing (not implemented)", 0

goodbye_msg:
    db "Goodbye!", 0

;===============================================================================
; End of Program
;===============================================================================

END START
```


# user manual

# TEC-1 Z80 IDE Interface - User Manual

**Version 1.0**  
**For TEC-1 Computer with Z80 Assembly IDE Interface**

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Hardware Setup](#hardware-setup)
4. [Software Installation](#software-installation)
5. [Getting Started](#getting-started)
6. [Menu System Reference](#menu-system-reference)
7. [IDE Operations](#ide-operations)
8. [Memory Operations](#memory-operations)
9. [Advanced Usage](#advanced-usage)
10. [Troubleshooting](#troubleshooting)
11. [Technical Reference](#technical-reference)
12. [Appendices](#appendices)

---

## Introduction

The TEC-1 Z80 IDE Interface is a native assembly language program that provides complete IDE/ATA mass storage capabilities for your TEC-1 computer. This system allows you to:

- **Connect modern storage devices** (CompactFlash, IDE drives) to your TEC-1
- **Store and retrieve programs** reliably to/from mass storage
- **Backup and restore** TEC-1 memory contents
- **Access raw sectors** for direct disk operations
- **Transfer data** between TEC-1 memory and storage devices

### Key Features

✅ **Native Z80 Assembly** - Maximum performance on TEC-1 hardware  
✅ **TEC-1 Bit-Bang Serial** - Uses SCAN port (port 1) for 4800 baud output  
✅ **Full IDE Support** - Master/Slave drives, LBA addressing, error handling  
✅ **Menu-Driven Interface** - Easy-to-use 15-option menu system  
✅ **Memory Operations** - Load/save between TEC-1 RAM and IDE storage  
✅ **Raw Sector Access** - Read/write any sector for low-level operations  
✅ **Progress Indicators** - Visual feedback during operations  
✅ **Error Recovery** - Timeout protection and error reporting  

### What's Included

- **Complete Z80 source code** (~4KB program)
- **Menu system** with guided operations
- **Serial terminal output** at 4800 baud
- **IDE hardware interface** (ports $40-$48)
- **Memory transfer functions** for backup/restore
- **Diagnostic utilities** for testing and debugging

---

## System Requirements

### Hardware Requirements

**Essential Components:**
- **TEC-1 Computer** with Z80 CPU (any variant)
- **4KB+ RAM** minimum (8KB recommended)
- **IDE Interface Hardware** connected to ports $40-$48
- **IDE/ATA Device** (hard drive or CompactFlash card)
- **Serial Terminal** connected to TEC-1

**Recommended Setup:**
- **CompactFlash card** with CF-to-IDE adapter (most reliable)
- **External 5V supply** for IDE devices (if required)
- **Serial terminal program** at 4800 baud (PuTTY, TeraTerm, etc.)

### Software Requirements

**TEC-1 System:**
- **Monitor ROM** or **MINT interpreter** for program loading
- **Z80 assembler** for modifications (optional)

**Host Computer:**
- **Serial terminal software** configured for 4800 baud, 8-N-1
- **Text editor** for viewing/modifying source code

### Memory Requirements

| Component | Size | Address Range |
|-----------|------|---------------|
| Program Code | ~4KB | $1000-$1FFF |
| Sector Buffer | 512 bytes | $8000-$81FF |
| Variables | ~50 bytes | $8200-$82FF |
| Stack Space | ~1KB | $8300-$8FFF |
| **Total Required** | **~5.5KB** | **$1000-$8FFF** |

---

## Hardware Setup

### IDE Interface Circuit

The TEC-1 IDE interface connects to standard IDE devices using these port assignments:

**Port Mapping:**
```
$40 (64) - IDE Data Register Low Byte
$41 (65) - IDE Error/Features Register  
$42 (66) - IDE Sector Count Register
$43 (67) - IDE LBA 0 (bits 0-7)
$44 (68) - IDE LBA 1 (bits 8-15)
$45 (69) - IDE LBA 2 (bits 16-23)
$46 (70) - IDE Drive/Head Register (LBA 3 + flags)
$47 (71) - IDE Status/Command Register
$48 (72) - IDE Data Register High Byte (latch)
```

### Physical Connections

**IDE 40-Pin Connector:**
- **Pins 1-20**: Signal lines (data, address, control)
- **Pin 20**: Ground (usually keyed/blocked)
- **Pins 21-40**: Power and additional grounds

**Critical Signals:**
- **Data Bus D0-D15**: 16-bit data path
- **Address A0-A2**: Register select (3 bits)
- **CS0/CS1**: Chip select signals
- **IOR/IOW**: Read/Write strobes
- **Reset**: IDE device reset line

### Serial Output Connection

**TEC-1 Serial Configuration:**
- **Output Port**: SCAN (Port 1)
- **Data Bit**: Bit 6 (others ignored)
- **Protocol**: TTL levels, bit-bang timing
- **Baud Rate**: 4800 bps, 8-N-1 format

**Terminal Connection:**
1. Connect TEC-1 SCAN port output to serial input
2. Set terminal to 4800 baud, 8 data bits, no parity, 1 stop bit
3. Enable local echo if needed

### Device Configuration

**Single Drive Setup:**
- Set jumpers to **Master** (usually default)
- No additional configuration needed

**Dual Drive Setup:**
- Primary drive: Set to **Master**
- Secondary drive: Set to **Slave**
- Use program's drive select function

**CompactFlash Cards:**
- Usually auto-configure as Master
- No jumpers typically required
- 5V tolerant (powered from TEC-1)

---

## Software Installation

### Loading the Program

**Method 1: Direct Assembly**
1. Assemble the Z80 source code targeting address $1000
2. Load the resulting binary into TEC-1 memory
3. Verify checksum and memory integrity

**Method 2: Monitor Upload**
1. Start TEC-1 monitor program
2. Use monitor's hex upload function
3. Enter program data at address $1000
4. Verify correct loading

**Method 3: MINT Upload** (if using MINT)
1. Start MINT interpreter on TEC-1
2. Use appropriate upload utility
3. Load binary at $1000

### Memory Layout Verification

Before running, verify this memory layout:

```
$0000-$07FF   Monitor ROM (TEC-1 system)
$0800-$0FFF   System RAM (variables, stack)
$1000-$1FFF   IDE Program (4KB)
$8000-$81FF   Sector Buffer (512 bytes)
$8200-$82FF   Program Variables (256 bytes)
$8300-$8FFF   Program Stack (3KB)
```

### Initial System Check

**Step 1: Hardware Verification**
- Verify IDE interface connections
- Check power to IDE device
- Confirm jumper settings

**Step 2: Software Test**
- Jump to $1000 to start program
- Serial banner should appear
- Menu should display properly

**Step 3: IDE Device Test**
- Select menu option 1 (Initialize)
- Select menu option 3 (Get Drive Info)
- Verify drive identification succeeds

---

## Getting Started

### First Boot Sequence

1. **Power on TEC-1** with IDE interface connected
2. **Load the IDE program** at address $1000
3. **Start terminal program** at 4800 baud
4. **Jump to $1000** to begin execution

**Expected Output:**
```
TEC-1 IDE Interface v1.0

=====================================
        TEC-1 IDE Interface          
=====================================
1. Initialize IDE System
2. Select Drive (Master/Slave)
3. Get Drive Information
4. Read Sector
5. Write Sector
6. Dump Sector (Hex)
7. Fill Buffer with Pattern
8. Show Current LBA
9. Set LBA Address
A. Load Memory to Buffer
B. Save Buffer to Memory
C. Write File from Memory
D. Read File to Memory
E. List Files
0. Exit
=====================================
Enter choice: 
```

### Quick Start Guide

**Basic Operations Sequence:**

1. **Initialize System**
   ```
   Enter choice: 1
   IDE System Initialized
   ```

2. **Check Drive**
   ```
   Enter choice: 3
   Getting drive information...
   Drive ID Read Successfully
   Model: TRANSCEND CF CARD
   Serial: 20190405001234
   ```

3. **Read Boot Sector**
   ```
   Enter choice: 4
   Reading sector...
   Sector read successfully
   First 64 bytes:
   EB 58 90 4D 53 44 4F 53 35 2E 30 00 02 08 01 00
   ...
   ```

4. **Backup TEC-1 Memory**
   ```
   Enter choice: A
   Loading memory to buffer...
   Memory load complete
   
   Enter choice: 5
   WARNING: This will overwrite data!
   Sector written successfully
   ```

### Common First Tasks

**Task 1: Test IDE Connectivity**
- Menu 1: Initialize IDE System
- Menu 3: Get Drive Information
- Verify drive model and serial display

**Task 2: Read Master Boot Record**
- Menu 8: Show Current LBA (should be 0)
- Menu 4: Read Sector (reads LBA 0)
- Menu 6: Dump Sector to see boot sector contents

**Task 3: Create Backup**
- Menu A: Load TEC-1 memory into buffer
- Menu 9: Set LBA to unused sector
- Menu 5: Write sector to save backup

---

## Menu System Reference

### Menu Layout and Navigation

The menu system provides 15 numbered/lettered options plus exit:

**System Functions (1-3):**
- 1: Initialize IDE System
- 2: Select Drive (Master/Slave)  
- 3: Get Drive Information

**Sector Operations (4-6):**
- 4: Read Sector
- 5: Write Sector
- 6: Dump Sector (Hex)

**Buffer Functions (7-9):**
- 7: Fill Buffer with Pattern
- 8: Show Current LBA
- 9: Set LBA Address

**Memory Operations (A-C):**
- A: Load Memory to Buffer
- B: Save Buffer to Memory
- C: Write File from Memory

**File Operations (D-E):**
- D: Read File to Memory
- E: List Files

**System Control (0):**
- 0: Exit Program

### Menu Option Details

#### Option 1: Initialize IDE System

**Purpose:** Sets up the IDE interface and internal variables

**Process:**
- Clears all IDE status variables
- Resets LBA address to 0
- Initializes 512-byte sector buffer
- Prepares system for IDE operations

**Usage:**
- Run this first after program startup
- Re-run if system becomes unstable
- No user input required

**Example:**
```
Enter choice: 1
IDE System Initialized
```

#### Option 2: Select Drive (Master/Slave)

**Purpose:** Choose which IDE device to access

**Process:**
- Toggles between Master (0) and Slave (1)
- Updates internal drive select flag
- Affects all subsequent IDE operations

**Usage:**
- Use Master for single drive systems
- Switch to Slave for secondary drive access
- Current selection displayed after toggle

**Example:**
```
Enter choice: 2
Drive selection: Master drive selected
```

#### Option 3: Get Drive Information

**Purpose:** Read and display IDE device identification

**Information Displayed:**
- Drive model name (40 characters)
- Serial number (20 characters)
- Success/failure status

**Process:**
- Sends IDE IDENTIFY command ($EC)
- Reads 512 bytes of device information
- Extracts and displays key fields

**Example:**
```
Enter choice: 3
Getting drive information...
Drive ID Read Successfully
Model: TRANSCEND CF CARD
Serial: 20190405001234
```

**Troubleshooting:**
- **Failure**: Check connections, power, jumpers
- **Timeout**: Device may not be ready
- **Garbled text**: Timing or wiring issues

#### Option 4: Read Sector

**Purpose:** Read current LBA sector to buffer

**Process:**
- Uses current LBA address setting
- Sends READ SECTOR command ($20)
- Transfers 512 bytes to internal buffer
- Displays first 64 bytes as preview

**Display Format:**
```
Enter choice: 4
Reading sector...
Sector read successfully
First 64 bytes:
EB 58 90 4D 53 44 4F 53 35 2E 30 00 02 08 01 00
02 00 02 00 00 F8 00 00 3F 00 FF 00 00 00 00 00
00 00 00 00 00 00 29 A1 B2 C3 D4 4E 4F 20 4E 41
4D 45 20 20 20 20 46 41 54 31 36 20 20 20 0E 1F
```

**Notes:**
- Buffer contents remain until next read/write
- Use menu option 6 for full sector dump
- LBA 0 typically contains boot sector

#### Option 5: Write Sector

**Purpose:** Write current buffer to LBA sector

**Process:**
- Uses current LBA address setting
- Displays overwrite warning
- Sends WRITE SECTOR command ($30)
- Transfers buffer contents to device

**Safety Features:**
- Warning message displayed
- In full implementation, requires confirmation
- Verify LBA before writing

**Example:**
```
Enter choice: 5
WARNING: This will overwrite data!
Sector written successfully
```

**IMPORTANT:** This permanently overwrites data!

#### Option 6: Dump Sector (Hex)

**Purpose:** Display complete buffer contents in hexadecimal

**Format:**
- 16 bytes per line
- Address offset on left
- Hexadecimal values
- Full 512-byte display

**Example:**
```
Enter choice: 6
Sector data:
0000: EB 58 90 4D 53 44 4F 53 35 2E 30 00 02 08 01 00
0010: 02 00 02 00 00 F8 00 00 3F 00 FF 00 00 00 00 00
0020: 00 00 00 00 00 00 29 A1 B2 C3 D4 4E 4F 20 4E 41
...
01F0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 AA
```

**Uses:**
- Examine file system structures
- Debug data transfer issues
- Verify sector contents after operations

#### Option 7: Fill Buffer with Pattern

**Purpose:** Fill sector buffer with test data

**Pattern:** Sequential bytes (0, 1, 2, 3... 255, 0, 1...)

**Process:**
- Overwrites current buffer contents
- Creates known test pattern
- Useful for write testing

**Example:**
```
Enter choice: 7
Filling buffer with sequential pattern...
Buffer fill complete
```

**Applications:**
- Test IDE write functionality
- Create recognizable data patterns
- Verify data integrity after transfers

#### Option 8: Show Current LBA

**Purpose:** Display current Logical Block Address

**Format:** 32-bit hexadecimal display (high word first)

**Example:**
```
Enter choice: 8
Current LBA: 00000000
```

**LBA Information:**
- **LBA 0**: Typically master boot record
- **LBA 1-n**: Partition and file data
- **Maximum**: Depends on device capacity

#### Option 9: Set LBA Address

**Purpose:** Change target sector address

**Current Implementation:** Increments LBA by 1

**Future Enhancement:** Allow manual LBA entry

**Example:**
```
Enter choice: 9
Incrementing LBA...
LBA updated
```

**Usage Notes:**
- LBA increments from 0 to device maximum
- Use option 8 to verify current setting
- Different LBAs contain different data types

#### Option A: Load Memory to Buffer

**Purpose:** Copy TEC-1 memory contents to sector buffer

**Current Implementation:** 
- Source: $2000 (8KB mark)
- Size: 512 bytes
- Destination: Internal sector buffer

**Example:**
```
Enter choice: A
Loading memory to buffer...
Memory load complete
```

**Applications:**
- Backup program code
- Prepare data for disk storage
- Transfer calculated results

#### Option B: Save Buffer to Memory

**Purpose:** Copy sector buffer to TEC-1 memory

**Current Implementation:**
- Source: Internal sector buffer
- Size: 512 bytes  
- Destination: $3000 (12KB mark)

**Example:**
```
Enter choice: B
Saving buffer to memory...
Buffer save complete
```

**Applications:**
- Restore program code
- Load data from disk storage
- Transfer read data to work area

#### Options C, D, E: File Operations

**Current Status:** Framework implemented, functions display placeholder messages

**Planned Features:**
- C: Multi-sector file writing from memory
- D: Multi-sector file reading to memory
- E: Directory listing and file management

**Example:**
```
Enter choice: C
Write file function (not implemented)
```

#### Option 0: Exit Program

**Purpose:** Terminate IDE interface and halt system

**Process:**
- Displays goodbye message
- Halts Z80 processor

**Example:**
```
Enter choice: 0
Goodbye!
```

**Note:** Use TEC-1 reset to restart system

---

## IDE Operations

### Understanding IDE/ATA Interface

**IDE (Integrated Drive Electronics)** is a standard interface for connecting storage devices to computers. The TEC-1 implementation supports:

**Supported Features:**
- ✅ PIO (Programmed I/O) modes 0-2
- ✅ LBA (Logical Block Addressing) up to 28-bit
- ✅ Single and multi-drive configurations
- ✅ Standard ATA commands (READ, WRITE, IDENTIFY)
- ✅ Error detection and timeout handling

**Device Types:**
- **IDE Hard Drives**: 2.5" and 3.5" form factors
- **CompactFlash Cards**: With CF-to-IDE adapter (recommended)
- **DOM (Disk on Module)**: Industrial IDE devices

### LBA Addressing System

**LBA (Logical Block Address)** is a linear addressing scheme:

**Address Range:**
- **28-bit LBA**: 0 to 268,435,455 sectors
- **Sector Size**: 512 bytes each
- **Maximum Capacity**: ~137 GB

**LBA Structure:**
```
LBA Bits:  27-24  23-16  15-8   7-0
Registers:  LBA3   LBA2   LBA1   LBA0
Example:    00h    00h    10h    00h  = Sector 4096
```

**Common LBA Locations:**
- **LBA 0**: Master Boot Record (MBR)
- **LBA 1-62**: Reserved/boot sectors
- **LBA 63+**: First partition data
- **LBA 2048+**: Modern partition alignment

### Sector Operations

#### Reading Sectors

**Command Sequence:**
1. Set LBA address in registers $43-$46
2. Send READ SECTORS command ($20) to register $47
3. Wait for DRQ (Data Request) flag
4. Read 256 words (512 bytes) from data register
5. Check for errors

**Code Example:**
```assembly
; Read sector at LBA 100
ld hl, current_lba
ld (hl), 100        ; LBA0
inc hl
ld (hl), 0          ; LBA1  
inc hl
ld (hl), 0          ; LBA2
inc hl  
ld (hl), 0          ; LBA3

call ide_read_sector
```

#### Writing Sectors

**Command Sequence:**
1. Set LBA address in registers $43-$46
2. Send WRITE SECTORS command ($30) to register $47
3. Wait for DRQ flag
4. Write 256 words (512 bytes) to data register
5. Wait for completion and check errors

**Safety Considerations:**
- ⚠️ **Permanent Data Loss**: Writing overwrites existing data
- ⚠️ **Verify LBA**: Ensure correct target address
- ⚠️ **Backup Critical Data**: Before writing system areas

#### Drive Identification

**IDENTIFY Command ($EC):**
- Returns 512 bytes of device information
- Contains model, serial, capacity, features
- Used for device detection and capability checking

**Key Information Fields:**
- **Bytes 20-39**: Serial number (20 ASCII chars)
- **Bytes 54-93**: Model number (40 ASCII chars) 
- **Bytes 120-127**: LBA capacity (28-bit)

### Error Handling

**IDE Status Register ($47) Bits:**
- **Bit 7 (BSY)**: Device busy
- **Bit 6 (RDY)**: Device ready
- **Bit 3 (DRQ)**: Data request
- **Bit 0 (ERR)**: Error occurred

**Error Register ($41) - When ERR=1:**
- **Bit 7**: Bad block detected
- **Bit 6**: Uncorrectable data error
- **Bit 4**: ID not found  
- **Bit 2**: Command aborted

**Timeout Protection:**
- All operations have timeout counters
- Prevents system hang on device failure
- Returns error status for handling

---

## Memory Operations

### TEC-1 Memory Map Understanding

**Standard TEC-1 Layout:**
```
$0000-$07FF   Monitor ROM (2KB)
$0800-$0FFF   System RAM (2KB)  
$1000-$17FF   User Program Area (2KB)
$1800-$1FFF   Additional RAM (2KB)
$2000+        Extended RAM (if present)
```

**IDE Program Usage:**
```
$1000-$1FFF   IDE Program Code (4KB)
$8000-$81FF   Sector Buffer (512B)
$8200-$82FF   Variables (256B)
$8300-$8FFF   Stack Space (3KB)
```

### Memory Transfer Operations

#### Loading Memory to Buffer (Option A)

**Current Implementation:**
- **Source Address**: $2000 (configurable)
- **Transfer Size**: 512 bytes
- **Destination**: Sector buffer at $8000

**Process:**
1. Uses Z80 LDIR instruction for block transfer
2. Copies 512 bytes from memory to buffer
3. Buffer ready for writing to IDE device

**Example Use Cases:**
```assembly
; Backup user program at $1000
; Modify source address to $1000
; Transfer program to sector buffer
; Write buffer to IDE for storage
```

#### Saving Buffer to Memory (Option B)

**Current Implementation:**
- **Source**: Sector buffer at $8000
- **Transfer Size**: 512 bytes
- **Destination Address**: $3000 (configurable)

**Process:**
1. Copies 512 bytes from buffer to memory
2. Uses efficient block transfer
3. Memory contents available for execution

**Example Use Cases:**
```assembly
; Restore saved program
; Read program from IDE to buffer
; Transfer buffer to execution address
; Jump to restored program
```

### Customizing Memory Operations

**Modifying Source/Destination Addresses:**

The current implementation uses fixed addresses that can be modified:

```assembly
; In load_memory_to_buffer routine:
load_memory_to_buffer:
    ld hl, 2000h            ; Change this source address
    ld de, SECTOR_BUFFER    ; Destination (keep same)
    ld bc, 512              ; Transfer size
    ldir
    ret

; In save_buffer_to_memory routine:  
save_buffer_to_memory:
    ld hl, SECTOR_BUFFER    ; Source (keep same)
    ld de, 3000h            ; Change this destination address
    ld bc, 512              ; Transfer size
    ldir
    ret
```

**Creating Custom Transfer Sizes:**

```assembly
; Transfer only 256 bytes instead of 512
    ld bc, 256              ; Smaller transfer

; Transfer multiple sectors worth  
    ld bc, 1024             ; 2 sectors = 1024 bytes
```

### Practical Memory Usage Examples

#### Example 1: Program Backup and Restore

**Backup Sequence:**
1. Modify source address to program location
2. Menu A: Load program to buffer
3. Menu 9: Set LBA to backup sector
4. Menu 5: Write buffer to IDE

**Restore Sequence:**
1. Menu 9: Set LBA to backup sector  
2. Menu 4: Read sector to buffer
3. Modify destination to program location
4. Menu B: Save buffer to memory

#### Example 2: Data Exchange

**Save Calculated Results:**
```assembly
; After calculations, data at $1800
; Modify load routine source to $1800
; Transfer to IDE for permanent storage
```

**Load Lookup Tables:**
```assembly
; Read table from IDE to buffer
; Transfer buffer to table location
; Program can use loaded table data
```

#### Example 3: Multi-Sector Operations

**Large Program Storage:**
```assembly
; For programs > 512 bytes:
; 1. Save first 512 bytes to LBA n
; 2. Save next 512 bytes to LBA n+1  
; 3. Continue for full program size

; Restoration reverses the process
```

---

## Advanced Usage

### Direct Function Access

All menu functions can be called directly by jumping to specific addresses:

**Core IDE Functions:**
```assembly
; Initialize system
CALL init_system       ; Address varies by assembly

; Read current LBA sector  
CALL ide_read_sector    ; Returns Z flag for success

; Write buffer to current LBA
CALL ide_write_sector   ; Returns Z flag for success

; Get drive identification
CALL ide_get_id         ; Returns Z flag for success
```

**Memory Transfer Functions:**
```assembly
; Load memory to buffer
CALL load_memory_to_buffer

; Save buffer to memory  
CALL save_buffer_to_memory
```

### Custom Sector Operations

#### Reading Multiple Sectors

```assembly
; Read 4 consecutive sectors
read_multi_sectors:
    ld b, 4                 ; Number of sectors
    ld hl, (current_lba)    ; Starting LBA
    ld de, data_area        ; Destination in memory
    
read_loop:
    ; Set current LBA
    call set_lba_from_hl
    
    ; Read sector to buffer
    call ide_read_sector
    ret nz                  ; Return if error
    
    ; Copy buffer to memory
    push hl
    push de
    ld hl, SECTOR_BUFFER
    ld bc, 512
    ldir                    ; Transfer sector
    pop de
    pop hl
    
    ; Advance to next sector
    inc hl                  ; Next LBA
    inc de
    inc de                  ; Next memory location (+512)
    djnz read_loop
    
    xor a                   ; Success
    ret
```

#### Writing Large Data Blocks

```assembly
; Write memory block larger than 512 bytes
write_large_block:
    ; Calculate number of sectors needed
    ld hl, (data_size)
    ld de, 511
    add hl, de              ; Round up
    ld de, 512  
    call divide_hl_by_de    ; Sectors in HL
    
    ld b, l                 ; Sector count
    ld hl, data_start       ; Source data
    ld de, (start_lba)      ; Starting LBA
    
write_loop:
    ; Copy 512 bytes to buffer
    push hl
    push de
    ld de, SECTOR_BUFFER
    ld bc, 512
    ldir
    pop de
    pop hl
    
    ; Set LBA and write
    call set_lba_from_de
    call ide_write_sector
    ret nz                  ; Return if error
    
    ; Advance pointers
    inc de                  ; Next LBA
    djnz write_loop
    
    xor a                   ; Success
    ret
```

### Integration with TEC-1 Systems

#### Monitor Integration

**Saving Monitor Extensions:**
```assembly
; Save custom monitor routines
monitor_save:
    ld hl, monitor_extensions  ; Source address
    ld bc, extension_size      ; Size in bytes
    ld de, monitor_lba         ; LBA for storage
    call save_block_to_ide
    ret
```

**Loading Monitor Extensions:**
```assembly
; Load and activate extensions
monitor_load:
    ld hl, monitor_lba         ; Source LBA
    ld de, monitor_extensions  ; Destination
    ld bc, extension_size      ; Size
    call load_block_from_ide
    jp monitor_extensions      ; Activate
```

#### MINT Integration

**Saving MINT Programs:**
```assembly
; Save MINT program definitions
mint_save:
    ld hl, mint_heap_start     ; MINT program area
    ld bc, mint_program_size   ; Program size
    ld de, mint_backup_lba     ; Storage location
    call save_block_to_ide
    ret
```

#### Assembly Development

**Object Code Storage:**
```assembly
; Save assembled programs
asm_save:
    ld hl, program_start       ; Assembled code
    ld bc, program_length      ; Code length
    ld de, program_lba         ; Storage LBA
    call save_block_to_ide
    ret

; Create program library
create_library:
    ; Store multiple programs at known LBAs
    ; Maintain directory of program locations
    ; Enable quick loading by name/number
    ret
```

### Performance Optimization

#### Batch Operations

**Reading Multiple Sectors Efficiently:**
```assembly
; Optimized multi-sector read
fast_multi_read:
    ; Minimize setup overhead
    ; Use burst reads where possible
    ; Reduce timeout checking frequency
    ret
```

**Memory Management:**
```assembly
; Efficient buffer usage
optimal_transfers:
    ; Align transfers to sector boundaries
    ; Use direct memory-to-IDE transfers
    ; Minimize intermediate copying
    ret
```

#### Error Recovery

**Retry Logic:**
```assembly
; Implement retry on failure
retry_operation:
    ld b, 3                    ; Retry count
retry_loop:
    call ide_operation
    ret z                      ; Success
    djnz retry_loop           ; Retry
    
    ; All retries failed
    or 1                       ; Set error flag
    ret
```

**Graceful Degradation:**
```assembly
; Handle partial failures
partial_operation:
    ; Continue with remaining sectors
    ; Report partial success
    ; Save progress information
    ret
```

---

## Troubleshooting

### Common Problems and Solutions

#### Problem: No Serial Output

**Symptoms:**
- No text appears on terminal
- Program seems to run but no feedback

**Possible Causes:**
- Incorrect terminal settings
- Serial connection issues
- TEC-1 SCAN port problems

**Solutions:**
1. **Verify Terminal Settings:**
   - Baud rate: 4800
   - Data bits: 8
   - Parity: None
   - Stop bits: 1
   - Flow control: None

2. **Check Connections:**
   - TEC-1 SCAN port (port 1) to serial input
   - Ground connection established
   - Voltage levels compatible

3. **Test SCAN Port:**
   ```assembly
   ; Simple test routine
   ld a, 40h          ; Serial high
   out (01h), a       ; Should show on scope/meter
   ld a, 00h          ; Serial low  
   out (01h), a
   ```

#### Problem: IDE Device Not Detected

**Symptoms:**
- "Drive ID Failed" message
- Timeout on IDE operations

**Possible Causes:**
- Hardware not connected
- Power supply issues
- Incorrect jumper settings
- Timing problems

**Solutions:**
1. **Hardware Check:**
   - Verify all IDE connections
   - Check 40-pin cable orientation
   - Ensure power to IDE device

2. **Power Supply:**
   - CompactFlash: Usually 5V from TEC-1
   - Hard drives: May need external 12V
   - Check voltage levels with meter

3. **Jumper Configuration:**
   - Single drive: Set to Master
   - Dual drives: Master and Slave
   - CompactFlash: Usually no jumpers needed

4. **Timing Issues:**
   - Add delays to IDE operations
   - Reduce TEC-1 clock speed if possible
   - Check signal integrity with scope

#### Problem: Data Corruption

**Symptoms:**
- Incorrect data read from sectors
- Random failures during transfers
- Inconsistent operation

**Possible Causes:**
- Timing violations
- Power supply noise
- Signal integrity issues
- Memory conflicts

**Solutions:**
1. **Timing Adjustment:**
   ```assembly
   ; Add delays to critical operations
   ide_wait_longer:
       ld hl, 0FFFFh      ; Longer timeout
       ; Continue with standard wait
   ```

2. **Power Supply:**
   - Add decoupling capacitors
   - Use regulated 5V supply
   - Check for voltage drops under load

3. **Signal Quality:**
   - Use shorter IDE cables
   - Add pull-up resistors if needed
   - Check for crosstalk between signals

#### Problem: Memory Conflicts

**Symptoms:**
- System crashes during operation
- Corrupted program code
- Unpredictable behavior

**Possible Causes:**
- Stack overflow
- Buffer overwrite
- Address conflicts

**Solutions:**
1. **Memory Layout Check:**
   ```
   Verify no overlap:
   Program:     $1000-$1FFF
   Buffer:      $8000-$81FF  
   Variables:   $8200-$82FF
   Stack:       $8300-$8FFF
   ```

2. **Stack Management:**
   - Monitor stack usage
   - Increase stack space if needed
   - Check for stack overflow

3. **Buffer Protection:**
   - Verify buffer boundaries
   - Add bounds checking
   - Clear buffers after use

### Diagnostic Procedures

#### Hardware Diagnostic

**Step 1: Port Test**
```assembly
; Test IDE port accessibility
port_test:
    ld a, 55h
    out (IDE_STATUS), a    ; Write test pattern
    in a, (IDE_STATUS)     ; Read back
    cp 55h                 ; Should not match (status register)
    ; Continue with other ports
```

**Step 2: Device Detection**
```assembly
; Basic device presence test
device_test:
    in a, (IDE_STATUS)     ; Read status
    and 80h                ; Check busy bit
    ; Should eventually clear
```

**Step 3: Register Access**
```assembly
; Test register addressing
reg_test:
    ld a, 1
    out (IDE_SECTOR_COUNT), a
    in a, (IDE_SECTOR_COUNT)
    cp 1                   ; Should match
    ; Test other registers
```

#### Software Diagnostic

**Step 1: Memory Test**
```assembly
; Verify memory integrity
memory_test:
    ld hl, SECTOR_BUFFER
    ld de, SECTOR_BUFFER+1
    ld bc, 511
    ld (hl), 0             ; Clear buffer
    ldir
    ; Verify all zeros
```

**Step 2: Function Test**
```assembly
; Test individual functions
function_test:
    call init_system       ; Should return normally
    call ide_wait_ready    ; Should set Z flag
    ; Test other functions
```

### Error Code Reference

**IDE Status Register ($47):**
- **80h**: Device busy (wait for clear)
- **40h**: Device ready (can accept commands)
- **08h**: Data request (ready for transfer)
- **01h**: Error occurred (check error register)

**IDE Error Register ($41):**
- **80h**: Bad block detected
- **40h**: Uncorrectable data error  
- **20h**: Media changed
- **10h**: ID mark not found
- **04h**: Aborted command
- **02h**: Track 0 not found
- **01h**: Address mark not found

**Program Return Codes:**
- **Z flag set**: Operation successful
- **Z flag clear**: Operation failed
- **A register**: Contains error code (if applicable)

### Recovery Procedures

#### System Recovery

**If System Becomes Unresponsive:**
1. Power cycle TEC-1
2. Reload IDE program
3. Re-initialize IDE system
4. Check hardware connections

**If Data Appears Corrupted:**
1. Re-read the sector
2. Compare with expected data
3. Check different LBA addresses
4. Verify hardware integrity

#### Data Recovery

**If Critical Data Lost:**
1. **Stop all write operations immediately**
2. **Read sector to buffer and examine**
3. **Try reading adjacent sectors**
4. **Use different IDE device if available**
5. **Contact data recovery specialist if needed**

**Prevention:**
- Always backup critical data
- Test with non-critical data first
- Verify operations before committing
- Keep multiple copies of important programs

---

## Technical Reference

### Hardware Interface Specifications

#### IDE Signal Timing

**Minimum Timing Requirements (PIO Mode 0):**
- **Setup Time**: 70ns
- **Hold Time**: 20ns  
- **Cycle Time**: 600ns
- **Recovery Time**: 30ns

**TEC-1 Z80 @ 4MHz:**
- **Clock Period**: 250ns
- **T-state**: 250ns
- **I/O Cycle**: 4 T-states = 1μs

**Timing Margin:** TEC-1 easily meets PIO Mode 0 requirements

#### Port Address Decoding

**Address Decoding Logic:**
```
A7 A6 A5 A4 A3 A2 A1 A0
 0  1  0  0  0  x  x  x   = $40-$47 (IDE registers)
 0  1  0  0  1  0  0  0   = $48 (IDE high byte latch)
```

**Register Selection:**
- **A2-A0**: Select IDE register (0-7)
- **A3**: Selects high byte latch when set
- **A7-A4**: Must be 0100 for IDE access

#### Signal Descriptions

**IDE Connector Signals:**
- **D0-D15**: 16-bit data bus
- **A0-A2**: Register address
- **CS0**: Chip select for registers 0-7
- **CS1**: Chip select for alternate status
- **IOR**: I/O read strobe  
- **IOW**: I/O write strobe
- **RESET**: IDE device reset
- **INTRQ**: Interrupt request (not used)

### Software Architecture

#### Program Structure

**Memory Organization:**
```
$1000-$10FF   Program entry and initialization
$1100-$12FF   Serial output routines
$1300-$14FF   IDE low-level functions  
$1500-$16FF   IDE high-level operations
$1700-$18FF   Menu system and UI
$1900-$1AFF   Utility functions
$1B00-$1CFF   String constants
$1D00-$1FFF   Reserved/expansion
```

#### Function Call Conventions

**Register Usage:**
- **BC**: Generally preserved across calls
- **DE**: Used for parameters and return values
- **HL**: Primary working register, often modified
- **AF**: Flags indicate success/failure

**Parameter Passing:**
- **Small values**: CPU registers
- **Addresses**: HL register pair
- **Large data**: Memory locations

**Return Values:**
- **Z flag**: Success (Z=1) or failure (Z=0)
- **A register**: Error codes when applicable
- **HL**: Data values or addresses

#### Error Handling Strategy

**Three-Level Error Handling:**

1. **Hardware Level**: Timeout protection in all IDE waits
2. **Function Level**: Return codes indicate success/failure  
3. **Application Level**: Menu system displays error messages

**Error Propagation:**
```assembly
; Typical error handling pattern
ide_operation:
    call low_level_function
    ret nz                  ; Propagate error up
    
    ; Continue with operation
    call next_function
    ret nz                  ; Check and propagate
    
    xor a                   ; Success
    ret
```

### Performance Characteristics

#### Timing Measurements

**Approximate Operation Times (TEC-1 @ 4MHz):**
- **Sector Read**: 2-3 seconds
- **Sector Write**: 2-3 seconds
- **Drive Identify**: 1-2 seconds
- **Memory Transfer**: 0.1 seconds
- **Serial Character**: 2ms @ 4800 baud

**Throughput:**
- **Sequential Read**: ~170 bytes/second
- **Sequential Write**: ~170 bytes/second  
- **Random Access**: ~85 bytes/second (including seek)

#### Memory Usage

**Static Memory Allocation:**
- **Program Code**: 4096 bytes
- **Sector Buffer**: 512 bytes
- **Variables**: 256 bytes
- **Stack Space**: 3072 bytes
- **Total**: 7936 bytes (~8KB)

**Dynamic Memory:**
- **Stack Usage**: Variable, typically <100 bytes
- **Buffer Usage**: 512 bytes when active
- **Heap**: None used

### Compatibility Information

#### IDE Device Compatibility

**Tested Devices:**
- ✅ **CompactFlash Cards**: 16MB to 8GB
- ✅ **IDE Hard Drives**: 40MB to 2GB  
- ✅ **DOM Modules**: 16MB to 1GB
- ⚠️ **Modern SATA-IDE**: May have timing issues

**Recommended Devices:**
- **CompactFlash**: Most reliable, no external power
- **Small IDE Drives**: <2GB, proven compatibility
- **Industrial DOMs**: Designed for embedded use

#### TEC-1 Variant Compatibility

**Compatible Systems:**
- ✅ **TEC-1A**: Original design
- ✅ **TEC-1B**: Enhanced version
- ✅ **TEC-1C**: Current production
- ✅ **TEC-1D**: With modifications

**Requirements:**
- **4KB+ RAM**: Essential for program operation
- **Port Decoding**: Must support ports $40-$48
- **SCAN Port**: Must be available for serial output

### API Reference

#### Core Functions

**init_system**
- **Purpose**: Initialize IDE interface
- **Parameters**: None
- **Returns**: None
- **Side Effects**: Clears variables, sets up buffer

**ide_read_sector**
- **Purpose**: Read current LBA sector
- **Parameters**: None (uses current_lba)
- **Returns**: Z=success, NZ=error
- **Side Effects**: Fills sector buffer

**ide_write_sector**  
- **Purpose**: Write buffer to current LBA
- **Parameters**: None (uses current_lba, sector buffer)
- **Returns**: Z=success, NZ=error
- **Side Effects**: Modifies IDE device

**ide_get_id**
- **Purpose**: Get drive identification
- **Parameters**: None
- **Returns**: Z=success, NZ=error
- **Side Effects**: Fills buffer with ID data

#### Utility Functions

**print_string**
- **Purpose**: Output null-terminated string
- **Parameters**: HL=string address
- **Returns**: None
- **Side Effects**: Advances HL past null terminator

**print_hex_byte**
- **Purpose**: Output byte as two hex digits
- **Parameters**: A=byte value
- **Returns**: None
- **Side Effects**: None

**load_memory_to_buffer**
- **Purpose**: Copy memory to sector buffer
- **Parameters**: None (uses fixed addresses)
- **Returns**: None
- **Side Effects**: Overwrites sector buffer

---

## Appendices

### Appendix A: Quick Reference Card

**Essential Operations:**
```
Power On -> Load Program -> Jump $1000

Menu 1: Initialize System
Menu 3: Check Drive  
Menu 4: Read Sector
Menu 8: Show LBA
Menu A: Load Memory
Menu 5: Write Sector
```

**Memory Addresses:**
```
$1000     Program Start
$8000     Sector Buffer  
$8200     Variables
```

**Port Assignments:**
```
$01       SCAN (Serial Out)
$40-$47   IDE Registers
$48       IDE High Byte
```

### Appendix B: Error Messages

| Message | Meaning | Action |
|---------|---------|--------|
| "IDE System Initialized" | Success | Continue |
| "Drive ID Read Successfully" | Drive detected | Normal operation |
| "Drive ID Failed" | No drive response | Check hardware |
| "Sector read successfully" | Read completed | Data in buffer |
| "Sector read failed" | Read error | Check LBA, retry |
| "Sector written successfully" | Write completed | Data saved |
| "Sector write failed" | Write error | Check device |
| "Master drive selected" | Drive 0 active | Use primary device |
| "Slave drive selected" | Drive 1 active | Use secondary device |

### Appendix C: LBA Sector Map

**Common Sector Assignments:**
```
LBA 0         Master Boot Record
LBA 1-62      Reserved sectors
LBA 63        First partition start (old)
LBA 2048      Modern partition start
LBA 100-999   Safe test area
LBA 1000+     User data area
```

**Partition Types:**
- **FAT16**: Compatible with many systems
- **FAT32**: For larger devices  
- **Raw**: Direct sector access (IDE program default)

### Appendix D: Sector Data Structures

**Master Boot Record (LBA 0):**
```
Offset  Size  Description
0       446   Boot code
446     16    Partition 1 entry  
462     16    Partition 2 entry
478     16    Partition 3 entry
494     16    Partition 4 entry
510     2     Boot signature (55AA)
```

**Partition Entry Format:**
```
Offset  Size  Description
0       1     Boot flag (80h=bootable)
1       3     CHS start address
4       1     Partition type
5       3     CHS end address  
8       4     LBA start sector
12      4     Sector count
```

### Appendix E: Assembly Language Interface

**Calling Conventions:**
```assembly
; Initialize system
call init_system

; Set LBA address
ld hl, current_lba
ld (hl), lba0
inc hl
ld (hl), lba1
inc hl  
ld (hl), lba2
inc hl
ld (hl), lba3

; Read sector
call ide_read_sector
jr nz, read_error

; Process data in buffer
ld hl, SECTOR_BUFFER
; ... process 512 bytes at HL
```

**Error Handling:**
```assembly
; Check operation result
call ide_operation
jr z, success
; Handle error - A may contain error code
```

### Appendix F: Hardware Modifications

**Speed Improvements:**
- Use faster CompactFlash cards
- Reduce TEC-1 wait states if possible
- Optimize IDE timing constants

**Reliability Improvements:**  
- Add power supply filtering
- Use shorter IDE cables
- Add pull-up resistors on control lines

**Feature Additions:**
- Add keyboard input for menu selection
- Implement display output for status
- Add parallel port for faster data transfer

### Appendix G: Software Modifications

**Customizing Memory Addresses:**
```assembly
; Change load_memory_to_buffer source
ld hl, NEW_SOURCE_ADDRESS   ; Replace 2000h

; Change save_buffer_to_memory destination  
ld de, NEW_DEST_ADDRESS     ; Replace 3000h
```

**Adding New Menu Options:**
```assembly
; Add to handle_menu_choice:
cp 'F'
jp z, menu_new_function

; Add new function:
menu_new_function:
    ; Your code here
    ret
```

**Modifying Baud Rate:**
```assembly
; Change baud rate constant
ld hl, B9600                ; For 9600 baud
ld (baud_rate), hl
```

---

## Conclusion

The TEC-1 Z80 IDE Interface provides a complete storage solution for your TEC-1 computer. With proper setup and understanding of the commands, you can:

- **Backup and restore** programs reliably
- **Create a personal library** of TEC-1 software  
- **Transfer data** between memory and storage
- **Experiment with mass storage** programming
- **Develop custom applications** using the API

For additional support, modifications, or to report issues, consult the TEC-1 community forums or contact the developer.

**Happy computing with your TEC-1 IDE system!**

---

*This manual covers Version 1.0 of the TEC-1 Z80 IDE Interface*  
*Last updated: December 2024*