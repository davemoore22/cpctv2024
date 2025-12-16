                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module instruct
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _v_reset_timers
                             12 	.globl _v_interrupt
                             13 	.globl _v_draw_logo
                             14 	.globl _v_print_c
                             15 	.globl _v_wipe_scr
                             16 	.globl _v_clr_scr
                             17 	.globl _v_reset_pal
                             18 	.globl _v_blk_scr
                             19 	.globl _cpct_waitVSYNC
                             20 	.globl _cpct_isAnyKeyPressed
                             21 	.globl _cpct_removeInterruptHandler
                             22 	.globl _cpct_setInterruptHandler
                             23 	.globl _i_start
                             24 	.globl _i_stop
                             25 ;--------------------------------------------------------
                             26 ; special function registers
                             27 ;--------------------------------------------------------
                             28 ;--------------------------------------------------------
                             29 ; ram data
                             30 ;--------------------------------------------------------
                             31 	.area _DATA
                             32 ;--------------------------------------------------------
                             33 ; ram data
                             34 ;--------------------------------------------------------
                             35 	.area _INITIALIZED
                             36 ;--------------------------------------------------------
                             37 ; absolute external ram data
                             38 ;--------------------------------------------------------
                             39 	.area _DABS (ABS)
                             40 ;--------------------------------------------------------
                             41 ; global & static initialisations
                             42 ;--------------------------------------------------------
                             43 	.area _HOME
                             44 	.area _GSINIT
                             45 	.area _GSFINAL
                             46 	.area _GSINIT
                             47 ;--------------------------------------------------------
                             48 ; Home
                             49 ;--------------------------------------------------------
                             50 	.area _HOME
                             51 	.area _HOME
                             52 ;--------------------------------------------------------
                             53 ; code
                             54 ;--------------------------------------------------------
                             55 	.area _CODE
                             56 ;src/instruct.c:27: void i_start(void) {
                             57 ;	---------------------------------
                             58 ; Function i_start
                             59 ; ---------------------------------
   20C7                      60 _i_start::
   20C7 3B            [ 6]   61 	dec	sp
                             62 ;src/instruct.c:29: bool kp = false;
   20C8 FD 21 00 00   [14]   63 	ld	iy, #0
   20CC FD 39         [15]   64 	add	iy, sp
   20CE FD 36 00 00   [19]   65 	ld	0 (iy), #0x00
                             66 ;src/instruct.c:32: v_blk_scr();
   20D2 CD 4B 32      [17]   67 	call	_v_blk_scr
                             68 ;src/instruct.c:33: v_clr_scr();
   20D5 CD CB 32      [17]   69 	call	_v_clr_scr
                             70 ;src/instruct.c:36: v_draw_logo();
   20D8 CD 0C 32      [17]   71 	call	_v_draw_logo
                             72 ;src/instruct.c:37: i_draw_instructions();
   20DB CD 1C 21      [17]   73 	call	_i_draw_instructions
                             74 ;src/instruct.c:38: v_reset_pal();
   20DE CD 06 34      [17]   75 	call	_v_reset_pal
                             76 ;src/instruct.c:40: v_reset_timers();
   20E1 CD A4 34      [17]   77 	call	_v_reset_timers
                             78 ;src/instruct.c:41: cpct_waitVSYNC();
   20E4 CD E3 90      [17]   79 	call	_cpct_waitVSYNC
                             80 ;src/instruct.c:42: cpct_setInterruptHandler(v_interrupt);
   20E7 21 B4 34      [10]   81 	ld	hl, #_v_interrupt
   20EA CD 81 92      [17]   82 	call	_cpct_setInterruptHandler
                             83 ;src/instruct.c:45: while (!kp)
   20ED                      84 00101$:
   20ED 21 00 00      [10]   85 	ld	hl, #0+0
   20F0 39            [11]   86 	add	hl, sp
   20F1 CB 46         [12]   87 	bit	0, (hl)
   20F3 20 0B         [12]   88 	jr	NZ,00104$
                             89 ;src/instruct.c:46: kp = cpct_isAnyKeyPressed();
   20F5 CD 60 90      [17]   90 	call	_cpct_isAnyKeyPressed
   20F8 AF            [ 4]   91 	xor	a, a
   20F9 BD            [ 4]   92 	cp	a, l
   20FA 17            [ 4]   93 	rla
   20FB 33            [ 6]   94 	inc	sp
   20FC F5            [11]   95 	push	af
   20FD 33            [ 6]   96 	inc	sp
   20FE 18 ED         [12]   97 	jr	00101$
   2100                      98 00104$:
   2100 33            [ 6]   99 	inc	sp
   2101 C9            [10]  100 	ret
   2102                     101 _title_loc:
   2102 01                  102 	.db #0x01	; 1
   2103 08                  103 	.db #0x08	; 8
   2104                     104 _text_loc:
   2104 01                  105 	.db #0x01	; 1
   2105 0B                  106 	.db #0x0b	; 11
   2106                     107 _key_loc:
   2106 01                  108 	.db #0x01	; 1
   2107 20                  109 	.db #0x20	; 32
                            110 ;src/instruct.c:50: void i_stop(void) {
                            111 ;	---------------------------------
                            112 ; Function i_stop
                            113 ; ---------------------------------
   2108                     114 _i_stop::
                            115 ;src/instruct.c:52: v_wipe_scr(true);
   2108 3E 01         [ 7]  116 	ld	a, #0x01
   210A F5            [11]  117 	push	af
   210B 33            [ 6]  118 	inc	sp
   210C CD 74 32      [17]  119 	call	_v_wipe_scr
   210F 33            [ 6]  120 	inc	sp
                            121 ;src/instruct.c:53: v_blk_scr();
   2110 CD 4B 32      [17]  122 	call	_v_blk_scr
                            123 ;src/instruct.c:54: v_clr_scr();
   2113 CD CB 32      [17]  124 	call	_v_clr_scr
                            125 ;src/instruct.c:55: cpct_removeInterruptHandler();
   2116 CD 85 8C      [17]  126 	call	_cpct_removeInterruptHandler
                            127 ;src/instruct.c:56: v_reset_timers();
   2119 C3 A4 34      [10]  128 	jp  _v_reset_timers
                            129 ;src/instruct.c:60: static void i_draw_instructions() {
                            130 ;	---------------------------------
                            131 ; Function i_draw_instructions
                            132 ; ---------------------------------
   211C                     133 _i_draw_instructions:
                            134 ;src/instruct.c:62: v_print_c(g_strings[48], title_loc.y * LINE_P_H, FONT_RED);
   211C 3A 03 21      [13]  135 	ld	a, (#(_title_loc + 0x0001) + 0)
   211F 4F            [ 4]  136 	ld	c, a
   2120 87            [ 4]  137 	add	a, a
   2121 81            [ 4]  138 	add	a, c
   2122 87            [ 4]  139 	add	a, a
   2123 57            [ 4]  140 	ld	d, a
   2124 ED 4B B2 69   [20]  141 	ld	bc, (#_g_strings + 96)
   2128 AF            [ 4]  142 	xor	a, a
   2129 F5            [11]  143 	push	af
   212A 33            [ 6]  144 	inc	sp
   212B D5            [11]  145 	push	de
   212C 33            [ 6]  146 	inc	sp
   212D C5            [11]  147 	push	bc
   212E CD DC 32      [17]  148 	call	_v_print_c
   2131 F1            [10]  149 	pop	af
   2132 F1            [10]  150 	pop	af
                            151 ;src/instruct.c:64: for (u8 y = 0; y < 14; y++)
   2133 0E 00         [ 7]  152 	ld	c, #0x00
   2135                     153 00103$:
   2135 79            [ 4]  154 	ld	a, c
   2136 D6 0E         [ 7]  155 	sub	a, #0x0e
   2138 30 2D         [12]  156 	jr	NC,00101$
                            157 ;src/instruct.c:66: ((y + text_loc.y) * LINE_P_H) + (y * 2), FONT_BLUE);
   213A 21 05 21      [10]  158 	ld	hl, #(_text_loc + 0x0001) + 0
   213D 6E            [ 7]  159 	ld	l, (hl)
   213E 09            [11]  160 	add	hl, bc
   213F 5D            [ 4]  161 	ld	e, l
   2140 29            [11]  162 	add	hl, hl
   2141 19            [11]  163 	add	hl, de
   2142 29            [11]  164 	add	hl, hl
   2143 79            [ 4]  165 	ld	a, c
   2144 87            [ 4]  166 	add	a, a
   2145 85            [ 4]  167 	add	a,l
   2146 47            [ 4]  168 	ld	b, a
                            169 ;src/instruct.c:65: v_print_c(g_strings[y + 30],
   2147 59            [ 4]  170 	ld	e, c
   2148 16 00         [ 7]  171 	ld	d, #0x00
   214A 21 1E 00      [10]  172 	ld	hl, #0x001e
   214D 19            [11]  173 	add	hl, de
   214E 29            [11]  174 	add	hl, hl
   214F 11 52 69      [10]  175 	ld	de, #_g_strings
   2152 19            [11]  176 	add	hl, de
   2153 5E            [ 7]  177 	ld	e, (hl)
   2154 23            [ 6]  178 	inc	hl
   2155 56            [ 7]  179 	ld	d, (hl)
   2156 C5            [11]  180 	push	bc
   2157 3E 01         [ 7]  181 	ld	a, #0x01
   2159 F5            [11]  182 	push	af
   215A 33            [ 6]  183 	inc	sp
   215B C5            [11]  184 	push	bc
   215C 33            [ 6]  185 	inc	sp
   215D D5            [11]  186 	push	de
   215E CD DC 32      [17]  187 	call	_v_print_c
   2161 F1            [10]  188 	pop	af
   2162 F1            [10]  189 	pop	af
   2163 C1            [10]  190 	pop	bc
                            191 ;src/instruct.c:64: for (u8 y = 0; y < 14; y++)
   2164 0C            [ 4]  192 	inc	c
   2165 18 CE         [12]  193 	jr	00103$
   2167                     194 00101$:
                            195 ;src/instruct.c:68: v_print_c(g_strings[49], key_loc.y * LINE_P_H, FONT_RED);
   2167 3A 07 21      [13]  196 	ld	a, (#(_key_loc + 0x0001) + 0)
   216A 4F            [ 4]  197 	ld	c, a
   216B 87            [ 4]  198 	add	a, a
   216C 81            [ 4]  199 	add	a, c
   216D 87            [ 4]  200 	add	a, a
   216E 47            [ 4]  201 	ld	b, a
   216F ED 5B B4 69   [20]  202 	ld	de, (#_g_strings + 98)
   2173 AF            [ 4]  203 	xor	a, a
   2174 F5            [11]  204 	push	af
   2175 33            [ 6]  205 	inc	sp
   2176 C5            [11]  206 	push	bc
   2177 33            [ 6]  207 	inc	sp
   2178 D5            [11]  208 	push	de
   2179 CD DC 32      [17]  209 	call	_v_print_c
   217C F1            [10]  210 	pop	af
   217D F1            [10]  211 	pop	af
   217E C9            [10]  212 	ret
                            213 	.area _CODE
                            214 	.area _INITIALIZER
                            215 	.area _CABS (ABS)
