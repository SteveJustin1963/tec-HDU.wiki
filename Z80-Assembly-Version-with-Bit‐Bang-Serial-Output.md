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
