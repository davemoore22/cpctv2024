                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module titles
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _v_reset_timers
                             12 	.globl _v_interrupt
                             13 	.globl _v_draw_logo
                             14 	.globl _v_print
                             15 	.globl _v_print_c
                             16 	.globl _v_wipe_scr
                             17 	.globl _v_clr_scr
                             18 	.globl _v_reset_pal
                             19 	.globl _v_blk_scr
                             20 	.globl _StopMusic
                             21 	.globl _PlayMusic
                             22 	.globl _cpct_isKeyPressed
                             23 	.globl _cpct_removeInterruptHandler
                             24 	.globl _cpct_setInterruptHandler
                             25 	.globl _t_in_titles
                             26 	.globl _t_start
                             27 	.globl _t_stop
                             28 ;--------------------------------------------------------
                             29 ; special function registers
                             30 ;--------------------------------------------------------
                             31 ;--------------------------------------------------------
                             32 ; ram data
                             33 ;--------------------------------------------------------
                             34 	.area _DATA
   A082                      35 _t_in_titles::
   A082                      36 	.ds 1
                             37 ;--------------------------------------------------------
                             38 ; ram data
                             39 ;--------------------------------------------------------
                             40 	.area _INITIALIZED
   A28F                      41 _int_idx:
   A28F                      42 	.ds 1
   A290                      43 _pal_idx:
   A290                      44 	.ds 1
   A291                      45 _frame_c:
   A291                      46 	.ds 2
                             47 ;--------------------------------------------------------
                             48 ; absolute external ram data
                             49 ;--------------------------------------------------------
                             50 	.area _DABS (ABS)
                             51 ;--------------------------------------------------------
                             52 ; global & static initialisations
                             53 ;--------------------------------------------------------
                             54 	.area _HOME
                             55 	.area _GSINIT
                             56 	.area _GSFINAL
                             57 	.area _GSINIT
                             58 ;--------------------------------------------------------
                             59 ; Home
                             60 ;--------------------------------------------------------
                             61 	.area _HOME
                             62 	.area _HOME
                             63 ;--------------------------------------------------------
                             64 ; code
                             65 ;--------------------------------------------------------
                             66 	.area _CODE
                             67 ;src/titles.c:37: cpct_keyID t_start(bool skip) {
                             68 ;	---------------------------------
                             69 ; Function t_start
                             70 ; ---------------------------------
   25F9                      71 _t_start::
   25F9 F5            [11]   72 	push	af
                             73 ;src/titles.c:40: u16 count = 0;
   25FA 21 00 00      [10]   74 	ld	hl, #0x0000
   25FD E3            [19]   75 	ex	(sp), hl
                             76 ;src/titles.c:43: v_blk_scr();
   25FE CD 4B 32      [17]   77 	call	_v_blk_scr
                             78 ;src/titles.c:44: v_clr_scr();
   2601 CD CB 32      [17]   79 	call	_v_clr_scr
                             80 ;src/titles.c:46: t_in_titles = true;
   2604 21 82 A0      [10]   81 	ld	hl,#_t_in_titles + 0
   2607 36 01         [10]   82 	ld	(hl), #0x01
                             83 ;src/titles.c:49: PlayMusic(0);
   2609 AF            [ 4]   84 	xor	a, a
   260A F5            [11]   85 	push	af
   260B 33            [ 6]   86 	inc	sp
   260C CD 0D 69      [17]   87 	call	_PlayMusic
   260F 33            [ 6]   88 	inc	sp
                             89 ;src/titles.c:52: if (!skip) {
   2610 21 04 00      [10]   90 	ld	hl, #4+0
   2613 39            [11]   91 	add	hl, sp
   2614 CB 46         [12]   92 	bit	0, (hl)
   2616 C2 D5 26      [10]   93 	jp	NZ, 00128$
                             94 ;src/titles.c:54: v_draw_logo();
   2619 CD 0C 32      [17]   95 	call	_v_draw_logo
                             96 ;src/titles.c:55: t_draw_titles();
   261C CD FE 26      [17]   97 	call	_t_draw_titles
                             98 ;src/titles.c:56: t_draw_menu();
   261F CD 89 27      [17]   99 	call	_t_draw_menu
                            100 ;src/titles.c:57: v_reset_pal();
   2622 CD 06 34      [17]  101 	call	_v_reset_pal
                            102 ;src/titles.c:60: v_reset_timers();
   2625 CD A4 34      [17]  103 	call	_v_reset_timers
                            104 ;src/titles.c:61: cpct_setInterruptHandler(v_interrupt);
   2628 21 B4 34      [10]  105 	ld	hl, #_v_interrupt
   262B CD 81 92      [17]  106 	call	_cpct_setInterruptHandler
                            107 ;src/titles.c:67: while (1) {
   262E                     108 00125$:
                            109 ;src/titles.c:68: ++count;
   262E FD 21 00 00   [14]  110 	ld	iy, #0
   2632 FD 39         [15]  111 	add	iy, sp
   2634 FD 34 00      [23]  112 	inc	0 (iy)
   2637 20 03         [12]  113 	jr	NZ,00176$
   2639 FD 34 01      [23]  114 	inc	1 (iy)
   263C                     115 00176$:
                            116 ;src/titles.c:71: if (count % 200 == 0) {
   263C 21 C8 00      [10]  117 	ld	hl, #0x00c8
   263F 4D            [ 4]  118 	ld	c, l
   2640 44            [ 4]  119 	ld	b, h
   2641 E1            [10]  120 	pop	hl
   2642 E5            [11]  121 	push	hl
   2643 C5            [11]  122 	push	bc
   2644 E5            [11]  123 	push	hl
   2645 CD 48 8E      [17]  124 	call	__moduint
   2648 F1            [10]  125 	pop	af
   2649 F1            [10]  126 	pop	af
   264A 7C            [ 4]  127 	ld	a, h
   264B B5            [ 4]  128 	or	a,l
   264C 20 6D         [12]  129 	jr	NZ,00121$
                            130 ;src/titles.c:72: if (cpct_isKeyPressed(Key_0)) {
   264E 21 04 01      [10]  131 	ld	hl, #0x0104
   2651 CD 16 8D      [17]  132 	call	_cpct_isKeyPressed
   2654 7D            [ 4]  133 	ld	a, l
   2655 B7            [ 4]  134 	or	a, a
   2656 28 06         [12]  135 	jr	Z,00118$
                            136 ;src/titles.c:75: return Key_0;
   2658 21 04 01      [10]  137 	ld	hl, #0x0104
   265B C3 D8 26      [10]  138 	jp	00130$
   265E                     139 00118$:
                            140 ;src/titles.c:77: } else if (cpct_isKeyPressed(Key_1)) {
   265E 21 08 01      [10]  141 	ld	hl, #0x0108
   2661 CD 16 8D      [17]  142 	call	_cpct_isKeyPressed
   2664 7D            [ 4]  143 	ld	a, l
   2665 B7            [ 4]  144 	or	a, a
   2666 28 05         [12]  145 	jr	Z,00115$
                            146 ;src/titles.c:80: return Key_1;
   2668 21 08 01      [10]  147 	ld	hl, #0x0108
   266B 18 6B         [12]  148 	jr	00130$
   266D                     149 00115$:
                            150 ;src/titles.c:82: } else if (cpct_isKeyPressed(Key_2)) {
   266D 21 08 02      [10]  151 	ld	hl, #0x0208
   2670 CD 16 8D      [17]  152 	call	_cpct_isKeyPressed
   2673 7D            [ 4]  153 	ld	a, l
   2674 B7            [ 4]  154 	or	a, a
   2675 28 17         [12]  155 	jr	Z,00112$
                            156 ;src/titles.c:85: g_music_sfx = !g_music_sfx;
   2677 FD 21 EA 9D   [14]  157 	ld	iy, #_g_music_sfx
   267B FD 7E 00      [19]  158 	ld	a, 0 (iy)
   267E EE 01         [ 7]  159 	xor	a, #0x01
   2680 FD 77 00      [19]  160 	ld	0 (iy), a
                            161 ;src/titles.c:86: if (!g_music_sfx)
   2683 FD CB 00 46   [20]  162 	bit	0, 0 (iy)
   2687 20 32         [12]  163 	jr	NZ,00121$
                            164 ;src/titles.c:87: StopMusic();
   2689 CD 4F 69      [17]  165 	call	_StopMusic
   268C 18 2D         [12]  166 	jr	00121$
   268E                     167 00112$:
                            168 ;src/titles.c:89: } else if (cpct_isKeyPressed(Key_3)) {
   268E 21 07 02      [10]  169 	ld	hl, #0x0207
   2691 CD 16 8D      [17]  170 	call	_cpct_isKeyPressed
   2694 7D            [ 4]  171 	ld	a, l
   2695 B7            [ 4]  172 	or	a, a
   2696 28 05         [12]  173 	jr	Z,00109$
                            174 ;src/titles.c:92: return Key_3;
   2698 21 07 02      [10]  175 	ld	hl, #0x0207
   269B 18 3B         [12]  176 	jr	00130$
   269D                     177 00109$:
                            178 ;src/titles.c:94: } else if (cpct_isKeyPressed(Key_4)) {
   269D 21 07 01      [10]  179 	ld	hl, #0x0107
   26A0 CD 16 8D      [17]  180 	call	_cpct_isKeyPressed
   26A3 7D            [ 4]  181 	ld	a, l
   26A4 B7            [ 4]  182 	or	a, a
   26A5 28 05         [12]  183 	jr	Z,00106$
                            184 ;src/titles.c:97: return Key_4;
   26A7 21 07 01      [10]  185 	ld	hl, #0x0107
   26AA 18 2C         [12]  186 	jr	00130$
   26AC                     187 00106$:
                            188 ;src/titles.c:99: } else if (cpct_isKeyPressed(Key_9)) {
   26AC 21 04 02      [10]  189 	ld	hl, #0x0204
   26AF CD 16 8D      [17]  190 	call	_cpct_isKeyPressed
   26B2 7D            [ 4]  191 	ld	a, l
   26B3 B7            [ 4]  192 	or	a, a
   26B4 28 05         [12]  193 	jr	Z,00121$
                            194 ;src/titles.c:102: return Key_9;
   26B6 21 04 02      [10]  195 	ld	hl, #0x0204
   26B9 18 1D         [12]  196 	jr	00130$
   26BB                     197 00121$:
                            198 ;src/titles.c:106: if (count > 30002)
   26BB 3E 32         [ 7]  199 	ld	a, #0x32
   26BD FD 21 00 00   [14]  200 	ld	iy, #0
   26C1 FD 39         [15]  201 	add	iy, sp
   26C3 FD BE 00      [19]  202 	cp	a, 0 (iy)
   26C6 3E 75         [ 7]  203 	ld	a, #0x75
   26C8 FD 9E 01      [19]  204 	sbc	a, 1 (iy)
   26CB D2 2E 26      [10]  205 	jp	NC, 00125$
                            206 ;src/titles.c:107: count = 0;
   26CE 21 00 00      [10]  207 	ld	hl, #0x0000
   26D1 E3            [19]  208 	ex	(sp), hl
   26D2 C3 2E 26      [10]  209 	jp	00125$
   26D5                     210 00128$:
                            211 ;src/titles.c:112: return Key_9;
   26D5 21 04 02      [10]  212 	ld	hl, #0x0204
   26D8                     213 00130$:
   26D8 F1            [10]  214 	pop	af
   26D9 C9            [10]  215 	ret
   26DA                     216 _text_loc:
   26DA 01                  217 	.db #0x01	; 1
   26DB 08                  218 	.db #0x08	; 8
   26DC                     219 _blurb_loc:
   26DC 01                  220 	.db #0x01	; 1
   26DD 19                  221 	.db #0x19	; 25
   26DE                     222 _menu_loc:
   26DE 0E                  223 	.db #0x0e	; 14
   26DF 0C                  224 	.db #0x0c	; 12
   26E0                     225 _menu_key_x:
   26E0 15                  226 	.db #0x15	; 21
   26E1                     227 _menu_name_x:
   26E1 1A                  228 	.db #0x1a	; 26
                            229 ;src/titles.c:117: void t_stop(void) {
                            230 ;	---------------------------------
                            231 ; Function t_stop
                            232 ; ---------------------------------
   26E2                     233 _t_stop::
                            234 ;src/titles.c:119: v_wipe_scr(true);
   26E2 3E 01         [ 7]  235 	ld	a, #0x01
   26E4 F5            [11]  236 	push	af
   26E5 33            [ 6]  237 	inc	sp
   26E6 CD 74 32      [17]  238 	call	_v_wipe_scr
   26E9 33            [ 6]  239 	inc	sp
                            240 ;src/titles.c:120: v_blk_scr();
   26EA CD 4B 32      [17]  241 	call	_v_blk_scr
                            242 ;src/titles.c:121: v_clr_scr();
   26ED CD CB 32      [17]  243 	call	_v_clr_scr
                            244 ;src/titles.c:122: cpct_removeInterruptHandler();
   26F0 CD 85 8C      [17]  245 	call	_cpct_removeInterruptHandler
                            246 ;src/titles.c:123: StopMusic();
   26F3 CD 4F 69      [17]  247 	call	_StopMusic
                            248 ;src/titles.c:124: t_in_titles = false;
   26F6 21 82 A0      [10]  249 	ld	hl,#_t_in_titles + 0
   26F9 36 00         [10]  250 	ld	(hl), #0x00
                            251 ;src/titles.c:125: v_reset_timers();
   26FB C3 A4 34      [10]  252 	jp  _v_reset_timers
                            253 ;src/titles.c:129: static void t_draw_titles(void) {
                            254 ;	---------------------------------
                            255 ; Function t_draw_titles
                            256 ; ---------------------------------
   26FE                     257 _t_draw_titles:
                            258 ;src/titles.c:131: u8 y = LINE_P_H * text_loc.y;
   26FE 3A DB 26      [13]  259 	ld	a, (#(_text_loc + 0x0001) + 0)
   2701 4F            [ 4]  260 	ld	c, a
   2702 87            [ 4]  261 	add	a, a
   2703 81            [ 4]  262 	add	a, c
   2704 87            [ 4]  263 	add	a, a
   2705 47            [ 4]  264 	ld	b, a
                            265 ;src/titles.c:132: v_print_c(g_strings[0], y, FONT_RED);
   2706 ED 5B 52 69   [20]  266 	ld	de, (#_g_strings + 0)
   270A C5            [11]  267 	push	bc
   270B AF            [ 4]  268 	xor	a, a
   270C F5            [11]  269 	push	af
   270D 33            [ 6]  270 	inc	sp
   270E C5            [11]  271 	push	bc
   270F 33            [ 6]  272 	inc	sp
   2710 D5            [11]  273 	push	de
   2711 CD DC 32      [17]  274 	call	_v_print_c
   2714 F1            [10]  275 	pop	af
   2715 F1            [10]  276 	pop	af
   2716 C1            [10]  277 	pop	bc
                            278 ;src/titles.c:133: y = y + (LINE_P_H) + 2;
   2717 78            [ 4]  279 	ld	a, b
   2718 C6 08         [ 7]  280 	add	a, #0x08
   271A 57            [ 4]  281 	ld	d, a
                            282 ;src/titles.c:134: v_print_c(g_strings[1], y, FONT_WHITE);
   271B ED 4B 54 69   [20]  283 	ld	bc, (#_g_strings + 2)
   271F 3E 02         [ 7]  284 	ld	a, #0x02
   2721 F5            [11]  285 	push	af
   2722 33            [ 6]  286 	inc	sp
   2723 D5            [11]  287 	push	de
   2724 33            [ 6]  288 	inc	sp
   2725 C5            [11]  289 	push	bc
   2726 CD DC 32      [17]  290 	call	_v_print_c
   2729 F1            [10]  291 	pop	af
   272A F1            [10]  292 	pop	af
                            293 ;src/titles.c:135: y = LINE_P_H * blurb_loc.y;
   272B 3A DD 26      [13]  294 	ld	a, (#(_blurb_loc + 0x0001) + 0)
   272E 4F            [ 4]  295 	ld	c, a
   272F 87            [ 4]  296 	add	a, a
   2730 81            [ 4]  297 	add	a, c
   2731 87            [ 4]  298 	add	a, a
   2732 47            [ 4]  299 	ld	b, a
                            300 ;src/titles.c:136: v_print_c(g_strings[2], y, FONT_RED);
   2733 ED 5B 56 69   [20]  301 	ld	de, (#_g_strings + 4)
   2737 C5            [11]  302 	push	bc
   2738 AF            [ 4]  303 	xor	a, a
   2739 F5            [11]  304 	push	af
   273A 33            [ 6]  305 	inc	sp
   273B C5            [11]  306 	push	bc
   273C 33            [ 6]  307 	inc	sp
   273D D5            [11]  308 	push	de
   273E CD DC 32      [17]  309 	call	_v_print_c
   2741 F1            [10]  310 	pop	af
   2742 F1            [10]  311 	pop	af
   2743 C1            [10]  312 	pop	bc
                            313 ;src/titles.c:137: y = y + (LINE_P_H) + 2;
   2744 78            [ 4]  314 	ld	a, b
   2745 C6 08         [ 7]  315 	add	a, #0x08
   2747 47            [ 4]  316 	ld	b, a
                            317 ;src/titles.c:138: v_print_c(g_strings[3], y, FONT_WHITE);
   2748 ED 5B 58 69   [20]  318 	ld	de, (#_g_strings + 6)
   274C C5            [11]  319 	push	bc
   274D 3E 02         [ 7]  320 	ld	a, #0x02
   274F F5            [11]  321 	push	af
   2750 33            [ 6]  322 	inc	sp
   2751 C5            [11]  323 	push	bc
   2752 33            [ 6]  324 	inc	sp
   2753 D5            [11]  325 	push	de
   2754 CD DC 32      [17]  326 	call	_v_print_c
   2757 F1            [10]  327 	pop	af
   2758 F1            [10]  328 	pop	af
   2759 C1            [10]  329 	pop	bc
                            330 ;src/titles.c:139: y = y + (LINE_P_H) + 2;
   275A 78            [ 4]  331 	ld	a, b
   275B C6 08         [ 7]  332 	add	a, #0x08
   275D 57            [ 4]  333 	ld	d, a
                            334 ;src/titles.c:140: v_print_c(g_strings[4], y, FONT_WHITE);
   275E ED 4B 5A 69   [20]  335 	ld	bc, (#_g_strings + 8)
   2762 3E 02         [ 7]  336 	ld	a, #0x02
   2764 F5            [11]  337 	push	af
   2765 33            [ 6]  338 	inc	sp
   2766 D5            [11]  339 	push	de
   2767 33            [ 6]  340 	inc	sp
   2768 C5            [11]  341 	push	bc
   2769 CD DC 32      [17]  342 	call	_v_print_c
   276C F1            [10]  343 	pop	af
   276D F1            [10]  344 	pop	af
                            345 ;src/titles.c:142: v_print_c(g_strings[5], y, FONT_RED);
   276E 2A 5C 69      [16]  346 	ld	hl, (#_g_strings + 10)
   2771 01 B4 00      [10]  347 	ld	bc, #0x00b4
   2774 C5            [11]  348 	push	bc
   2775 E5            [11]  349 	push	hl
   2776 CD DC 32      [17]  350 	call	_v_print_c
   2779 F1            [10]  351 	pop	af
   277A F1            [10]  352 	pop	af
                            353 ;src/titles.c:144: v_print_c(g_strings[6], y, FONT_WHITE);
   277B 2A 5E 69      [16]  354 	ld	hl, (#_g_strings + 12)
   277E 01 BC 02      [10]  355 	ld	bc, #0x02bc
   2781 C5            [11]  356 	push	bc
   2782 E5            [11]  357 	push	hl
   2783 CD DC 32      [17]  358 	call	_v_print_c
   2786 F1            [10]  359 	pop	af
   2787 F1            [10]  360 	pop	af
   2788 C9            [10]  361 	ret
                            362 ;src/titles.c:148: static void t_draw_menu(void) {
                            363 ;	---------------------------------
                            364 ; Function t_draw_menu
                            365 ; ---------------------------------
   2789                     366 _t_draw_menu:
   2789 DD E5         [15]  367 	push	ix
   278B DD 21 00 00   [14]  368 	ld	ix,#0
   278F DD 39         [15]  369 	add	ix,sp
   2791 F5            [11]  370 	push	af
   2792 F5            [11]  371 	push	af
                            372 ;src/titles.c:150: int ly = menu_loc.y;
   2793 3A DF 26      [13]  373 	ld	a, (#(_menu_loc + 0x0001) + 0)
   2796 DD 77 FE      [19]  374 	ld	-2 (ix), a
   2799 DD 36 FF 00   [19]  375 	ld	-1 (ix), #0x00
                            376 ;src/titles.c:154: t_draw_opt(g_strings[10], g_strings[16], ly);
   279D DD 5E FE      [19]  377 	ld	e, -2 (ix)
   27A0 ED 4B 72 69   [20]  378 	ld	bc, (#_g_strings + 32)
   27A4 2A 66 69      [16]  379 	ld	hl, (#_g_strings + 20)
   27A7 7B            [ 4]  380 	ld	a, e
   27A8 F5            [11]  381 	push	af
   27A9 33            [ 6]  382 	inc	sp
   27AA C5            [11]  383 	push	bc
   27AB E5            [11]  384 	push	hl
   27AC CD 47 28      [17]  385 	call	_t_draw_opt
   27AF F1            [10]  386 	pop	af
   27B0 F1            [10]  387 	pop	af
   27B1 33            [ 6]  388 	inc	sp
                            389 ;src/titles.c:155: t_draw_opt(g_strings[11], g_strings[17], ly += 2);
   27B2 DD 5E FE      [19]  390 	ld	e,-2 (ix)
   27B5 DD 56 FF      [19]  391 	ld	d,-1 (ix)
   27B8 13            [ 6]  392 	inc	de
   27B9 13            [ 6]  393 	inc	de
   27BA DD 73 FE      [19]  394 	ld	-2 (ix), e
   27BD DD 72 FF      [19]  395 	ld	-1 (ix), d
   27C0 ED 4B 74 69   [20]  396 	ld	bc, (#_g_strings + 34)
   27C4 2A 68 69      [16]  397 	ld	hl, (#_g_strings + 22)
   27C7 7B            [ 4]  398 	ld	a, e
   27C8 F5            [11]  399 	push	af
   27C9 33            [ 6]  400 	inc	sp
   27CA C5            [11]  401 	push	bc
   27CB E5            [11]  402 	push	hl
   27CC CD 47 28      [17]  403 	call	_t_draw_opt
   27CF F1            [10]  404 	pop	af
   27D0 F1            [10]  405 	pop	af
   27D1 33            [ 6]  406 	inc	sp
                            407 ;src/titles.c:156: t_draw_opt(g_strings[12], g_strings[18], ly += 2);
   27D2 DD 5E FE      [19]  408 	ld	e,-2 (ix)
   27D5 DD 56 FF      [19]  409 	ld	d,-1 (ix)
   27D8 13            [ 6]  410 	inc	de
   27D9 13            [ 6]  411 	inc	de
   27DA 33            [ 6]  412 	inc	sp
   27DB 33            [ 6]  413 	inc	sp
   27DC D5            [11]  414 	push	de
   27DD ED 4B 76 69   [20]  415 	ld	bc, (#_g_strings + 36)
   27E1 2A 6A 69      [16]  416 	ld	hl, (#_g_strings + 24)
   27E4 7B            [ 4]  417 	ld	a, e
   27E5 F5            [11]  418 	push	af
   27E6 33            [ 6]  419 	inc	sp
   27E7 C5            [11]  420 	push	bc
   27E8 E5            [11]  421 	push	hl
   27E9 CD 47 28      [17]  422 	call	_t_draw_opt
   27EC F1            [10]  423 	pop	af
   27ED F1            [10]  424 	pop	af
   27EE 33            [ 6]  425 	inc	sp
                            426 ;src/titles.c:157: t_draw_opt(g_strings[13], g_strings[19], ly += 2);
   27EF D1            [10]  427 	pop	de
   27F0 D5            [11]  428 	push	de
   27F1 13            [ 6]  429 	inc	de
   27F2 13            [ 6]  430 	inc	de
   27F3 DD 73 FE      [19]  431 	ld	-2 (ix), e
   27F6 DD 72 FF      [19]  432 	ld	-1 (ix), d
   27F9 ED 4B 78 69   [20]  433 	ld	bc, (#_g_strings + 38)
   27FD 2A 6C 69      [16]  434 	ld	hl, (#_g_strings + 26)
   2800 7B            [ 4]  435 	ld	a, e
   2801 F5            [11]  436 	push	af
   2802 33            [ 6]  437 	inc	sp
   2803 C5            [11]  438 	push	bc
   2804 E5            [11]  439 	push	hl
   2805 CD 47 28      [17]  440 	call	_t_draw_opt
   2808 F1            [10]  441 	pop	af
   2809 F1            [10]  442 	pop	af
   280A 33            [ 6]  443 	inc	sp
                            444 ;src/titles.c:158: t_draw_opt(g_strings[14], g_strings[20], ly += 2);
   280B DD 5E FE      [19]  445 	ld	e,-2 (ix)
   280E DD 56 FF      [19]  446 	ld	d,-1 (ix)
   2811 13            [ 6]  447 	inc	de
   2812 13            [ 6]  448 	inc	de
   2813 DD 73 FE      [19]  449 	ld	-2 (ix), e
   2816 DD 72 FF      [19]  450 	ld	-1 (ix), d
   2819 ED 4B 7A 69   [20]  451 	ld	bc, (#_g_strings + 40)
   281D 2A 6E 69      [16]  452 	ld	hl, (#_g_strings + 28)
   2820 7B            [ 4]  453 	ld	a, e
   2821 F5            [11]  454 	push	af
   2822 33            [ 6]  455 	inc	sp
   2823 C5            [11]  456 	push	bc
   2824 E5            [11]  457 	push	hl
   2825 CD 47 28      [17]  458 	call	_t_draw_opt
   2828 F1            [10]  459 	pop	af
   2829 F1            [10]  460 	pop	af
   282A 33            [ 6]  461 	inc	sp
                            462 ;src/titles.c:159: t_draw_opt(g_strings[15], g_strings[21], ly += 2);
   282B DD 5E FE      [19]  463 	ld	e,-2 (ix)
   282E DD 56 FF      [19]  464 	ld	d,-1 (ix)
   2831 13            [ 6]  465 	inc	de
   2832 13            [ 6]  466 	inc	de
   2833 ED 4B 7C 69   [20]  467 	ld	bc, (#_g_strings + 42)
   2837 2A 70 69      [16]  468 	ld	hl, (#_g_strings + 30)
   283A 7B            [ 4]  469 	ld	a, e
   283B F5            [11]  470 	push	af
   283C 33            [ 6]  471 	inc	sp
   283D C5            [11]  472 	push	bc
   283E E5            [11]  473 	push	hl
   283F CD 47 28      [17]  474 	call	_t_draw_opt
   2842 DD F9         [10]  475 	ld	sp,ix
   2844 DD E1         [14]  476 	pop	ix
   2846 C9            [10]  477 	ret
                            478 ;src/titles.c:163: static void t_draw_opt(const char *key, const char *str, const u8 y) {
                            479 ;	---------------------------------
                            480 ; Function t_draw_opt
                            481 ; ---------------------------------
   2847                     482 _t_draw_opt:
                            483 ;src/titles.c:166: v_print(key, menu_key_x, y * LINE_P_H, FONT_RED);
   2847 21 06 00      [10]  484 	ld	hl, #6+0
   284A 39            [11]  485 	add	hl, sp
   284B 7E            [ 7]  486 	ld	a, (hl)
   284C 4F            [ 4]  487 	ld	c, a
   284D 87            [ 4]  488 	add	a, a
   284E 81            [ 4]  489 	add	a, c
   284F 87            [ 4]  490 	add	a, a
   2850 57            [ 4]  491 	ld	d, a
   2851 21 E0 26      [10]  492 	ld	hl,#_menu_key_x + 0
   2854 46            [ 7]  493 	ld	b, (hl)
   2855 D5            [11]  494 	push	de
   2856 AF            [ 4]  495 	xor	a, a
   2857 F5            [11]  496 	push	af
   2858 33            [ 6]  497 	inc	sp
   2859 58            [ 4]  498 	ld	e, b
   285A D5            [11]  499 	push	de
   285B 21 07 00      [10]  500 	ld	hl, #7
   285E 39            [11]  501 	add	hl, sp
   285F 4E            [ 7]  502 	ld	c, (hl)
   2860 23            [ 6]  503 	inc	hl
   2861 46            [ 7]  504 	ld	b, (hl)
   2862 C5            [11]  505 	push	bc
   2863 CD 68 33      [17]  506 	call	_v_print
   2866 F1            [10]  507 	pop	af
   2867 F1            [10]  508 	pop	af
   2868 33            [ 6]  509 	inc	sp
   2869 D1            [10]  510 	pop	de
                            511 ;src/titles.c:167: v_print(str, menu_name_x, y * LINE_P_H, FONT_BLUE);
   286A 21 E1 26      [10]  512 	ld	hl,#_menu_name_x + 0
   286D 46            [ 7]  513 	ld	b, (hl)
   286E 3E 01         [ 7]  514 	ld	a, #0x01
   2870 F5            [11]  515 	push	af
   2871 33            [ 6]  516 	inc	sp
   2872 58            [ 4]  517 	ld	e, b
   2873 D5            [11]  518 	push	de
   2874 21 07 00      [10]  519 	ld	hl, #7
   2877 39            [11]  520 	add	hl, sp
   2878 4E            [ 7]  521 	ld	c, (hl)
   2879 23            [ 6]  522 	inc	hl
   287A 46            [ 7]  523 	ld	b, (hl)
   287B C5            [11]  524 	push	bc
   287C CD 68 33      [17]  525 	call	_v_print
   287F F1            [10]  526 	pop	af
   2880 F1            [10]  527 	pop	af
   2881 33            [ 6]  528 	inc	sp
   2882 C9            [10]  529 	ret
                            530 	.area _CODE
                            531 	.area _INITIALIZER
   A324                     532 __xinit__int_idx:
   A324 00                  533 	.db #0x00	; 0
   A325                     534 __xinit__pal_idx:
   A325 00                  535 	.db #0x00	; 0
   A326                     536 __xinit__frame_c:
   A326 00 00               537 	.dw #0x0000
                            538 	.area _CABS (ABS)
