A couple of things need to happen for you to use 80x50 mode;

1. You need to initialize 80x50 mode, which is supported by the VIC-III.
2. You need to move the screen memory to a larger area of RAM. This is because by default, the 80x25 mode uses 2000 characters, and 80x50 mode will use 4000 characters.
3. You probably want to clear the screen, so its not full of garbage.

This program demonstrates setting H640 V400 mode using the $D031 VIC-III hot register, moving the display memory pointer to bank 0 and then clearing the screen and color memory with DMA and writing directly to the screen memory in bank 0.

```asm
!cpu m65
!to "out/clearscreen.prg", cbm

    * = $2001

!8 $12,$20,$0a,$00,$fe,$02,$20,$30,$3a,$9e,$20
!pet "$2014"
!8 $00,$00,$00

start:
; H640 and V400 on using the VIC-III D031 hot register. This register is documented in
; the Mega65 book on Q-17, Q-40, and 12-8 and possibly elsewhere.
    lda	#%10001000
    tsb	$d031

; SCRNPTR = $0.8000 - bank 0 $8000. This could be shortened, as we could reuse the accumulator.
    lda	#$00
    sta	$d062
    lda	#$80
    sta	$d061
    lda	#$00
    sta	$d060

; set the border and background
    lda	#$00
    sta	$d021
    lda	#$02
    sta	$d020

; call the clearscreen routine with parameters in the X and Y registers.
    ldx	#32 ; space
    ldy	#05 ; green
    jsr	clearscreen

; at this point you could write to memory locations from $8000 to write directly to screen memory
; and it will display what you write there. In this case we write to half in the screen memory,
; offset by 39 characters, so we end up with an @ in the middle of the screen. In green.
    lda	#$00
    ldx	#39
    sta	$87d0,x

; loop forever
    loop: jmp loop

clearscreen:
; this routine clears the screen, setting the screen to the contents of the x register
; and sets the color memory with the contents of the y register. We do this by writing
; directly to the byte in the DMA sequence that is the value we'll be using in the
; DMA operation.

    stx	_character_code
    sty	_color_code

; fill screen memory, using DMA. Because we're writing to bank 0 we don't need to use
; the extended DMA operation to set the high byte. You could do this with a loop, but
; this is faster.
    sta	$d707
    !byte $0b, $00
    !byte $03, $a0, $0f ; fill 80x50 bytes
_character_code
    !byte $00, $00, $00
    !byte $00, $80, $00 ; starting at bank 0, $8000
    !byte $00, $00, $00


; Fill color memory. Because color memory is at $FF8.0000 we need to use the Mega65 enhanced
; DMA Job format for DMA operations, which is why there's the extra $81, $ff bytes at the start.
; see pages P-13 in the Mega65 Book for more detail on that.
    sta	$d707
    !byte $81, $ff ; destination $FFx.xxxx
    !byte $0b, $00
    !byte $03, $a0, $0f ; fill 80x50 bytes
_color_code
    !byte $01, $00, $00
    !byte $00, $00, $08 ; starting at (FF)8.0000
    !byte $00, $00, $00

    rts
```

Result:

<img width="1433" height="1149" alt="image" src="https://github.com/user-attachments/assets/622b08a6-0d63-4283-8c0b-528d880bc0dc" />
