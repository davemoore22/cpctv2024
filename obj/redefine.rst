                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module redefine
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
                             20 	.globl _u_map_char_to_key
                             21 	.globl _u_map_key_to_char
                             22 	.globl _u_wait
                             23 	.globl _cpct_waitVSYNC
                             24 	.globl _cpct_getKeypressedAsASCII
                             25 	.globl _cpct_isKeyPressed
                             26 	.globl _cpct_scanKeyboard_f
                             27 	.globl _cpct_removeInterruptHandler
                             28 	.globl _cpct_setInterruptHandler
                             29 	.globl _controls
                             30 	.globl _r_start
                             31 	.globl _r_stop
                             32 ;--------------------------------------------------------
                             33 ; special function registers
                             34 ;--------------------------------------------------------
                             35 ;--------------------------------------------------------
                             36 ; ram data
                             37 ;--------------------------------------------------------
                             38 	.area _DATA
   A070                      39 _controls::
   A070                      40 	.ds 18
                             41 ;--------------------------------------------------------
                             42 ; ram data
                             43 ;--------------------------------------------------------
                             44 	.area _INITIALIZED
                             45 ;--------------------------------------------------------
                             46 ; absolute external ram data
                             47 ;--------------------------------------------------------
                             48 	.area _DABS (ABS)
                             49 ;--------------------------------------------------------
                             50 ; global & static initialisations
                             51 ;--------------------------------------------------------
                             52 	.area _HOME
                             53 	.area _GSINIT
                             54 	.area _GSFINAL
                             55 	.area _GSINIT
                             56 ;--------------------------------------------------------
                             57 ; Home
                             58 ;--------------------------------------------------------
                             59 	.area _HOME
                             60 	.area _HOME
                             61 ;--------------------------------------------------------
                             62 ; code
                             63 ;--------------------------------------------------------
                             64 	.area _CODE
                             65 ;src/redefine.c:30: void r_start(void) {
                             66 ;	---------------------------------
                             67 ; Function r_start
                             68 ; ---------------------------------
   2234                      69 _r_start::
   2234 DD E5         [15]   70 	push	ix
   2236 DD 21 00 00   [14]   71 	ld	ix,#0
   223A DD 39         [15]   72 	add	ix,sp
   223C F5            [11]   73 	push	af
                             74 ;src/redefine.c:38: v_blk_scr();
   223D CD 4B 32      [17]   75 	call	_v_blk_scr
                             76 ;src/redefine.c:39: v_clr_scr();
   2240 CD CB 32      [17]   77 	call	_v_clr_scr
                             78 ;src/redefine.c:42: for (u8 i = 0; i < 9; i++)
   2243 01 70 A0      [10]   79 	ld	bc, #_controls+0
   2246 1E 00         [ 7]   80 	ld	e, #0x00
   2248                      81 00132$:
   2248 7B            [ 4]   82 	ld	a, e
   2249 D6 09         [ 7]   83 	sub	a, #0x09
   224B 30 1D         [12]   84 	jr	NC,00101$
                             85 ;src/redefine.c:43: controls[i] = g_controls[i];
   224D 6B            [ 4]   86 	ld	l, e
   224E 26 00         [ 7]   87 	ld	h, #0x00
   2250 29            [11]   88 	add	hl, hl
   2251 E5            [11]   89 	push	hl
   2252 FD E1         [14]   90 	pop	iy
   2254 FD 09         [15]   91 	add	iy, bc
   2256 3E 54         [ 7]   92 	ld	a, #<(_g_controls)
   2258 85            [ 4]   93 	add	a, l
   2259 6F            [ 4]   94 	ld	l, a
   225A 3E A0         [ 7]   95 	ld	a, #>(_g_controls)
   225C 8C            [ 4]   96 	adc	a, h
   225D 67            [ 4]   97 	ld	h, a
   225E 7E            [ 7]   98 	ld	a, (hl)
   225F 23            [ 6]   99 	inc	hl
   2260 56            [ 7]  100 	ld	d, (hl)
   2261 FD 77 00      [19]  101 	ld	0 (iy), a
   2264 FD 72 01      [19]  102 	ld	1 (iy), d
                            103 ;src/redefine.c:42: for (u8 i = 0; i < 9; i++)
   2267 1C            [ 4]  104 	inc	e
   2268 18 DE         [12]  105 	jr	00132$
   226A                     106 00101$:
                            107 ;src/redefine.c:46: v_draw_logo();
   226A C5            [11]  108 	push	bc
   226B CD 0C 32      [17]  109 	call	_v_draw_logo
   226E AF            [ 4]  110 	xor	a, a
   226F F5            [11]  111 	push	af
   2270 33            [ 6]  112 	inc	sp
   2271 CD BB 23      [17]  113 	call	_h_draw_redefine
   2274 33            [ 6]  114 	inc	sp
   2275 CD 06 34      [17]  115 	call	_v_reset_pal
   2278 CD A4 34      [17]  116 	call	_v_reset_timers
   227B CD E3 90      [17]  117 	call	_cpct_waitVSYNC
   227E 21 B4 34      [10]  118 	ld	hl, #_v_interrupt
   2281 CD 81 92      [17]  119 	call	_cpct_setInterruptHandler
   2284 C1            [10]  120 	pop	bc
                            121 ;src/redefine.c:55: while (current <= KEY_PAUSE) {
   2285 1E 00         [ 7]  122 	ld	e, #0x00
   2287                     123 00127$:
   2287 3E 04         [ 7]  124 	ld	a, #0x04
   2289 93            [ 4]  125 	sub	a, e
   228A DA 73 23      [10]  126 	jp	C, 00129$
                            127 ;src/redefine.c:58: cpct_scanKeyboard_f();
   228D C5            [11]  128 	push	bc
   228E D5            [11]  129 	push	de
   228F CD AC 8C      [17]  130 	call	_cpct_scanKeyboard_f
   2292 CD 32 8F      [17]  131 	call	_cpct_getKeypressedAsASCII
   2295 D1            [10]  132 	pop	de
   2296 C1            [10]  133 	pop	bc
   2297 55            [ 4]  134 	ld	d, l
                            135 ;src/redefine.c:62: if ((ascii != 0) && (ascii >= 65) && (ascii <= 122)) {
   2298 7A            [ 4]  136 	ld	a, d
   2299 B7            [ 4]  137 	or	a, a
   229A 28 29         [12]  138 	jr	Z,00121$
   229C 7A            [ 4]  139 	ld	a, d
   229D D6 41         [ 7]  140 	sub	a, #0x41
   229F 38 24         [12]  141 	jr	C,00121$
   22A1 3E 7A         [ 7]  142 	ld	a, #0x7a
   22A3 92            [ 4]  143 	sub	a, d
   22A4 3E 00         [ 7]  144 	ld	a, #0x00
   22A6 17            [ 4]  145 	rla
   22A7 6F            [ 4]  146 	ld	l, a
   22A8 CB 45         [ 8]  147 	bit	0, l
   22AA 20 19         [12]  148 	jr	NZ,00121$
                            149 ;src/redefine.c:64: if (ascii >= 'a' && ascii <= 'z')
   22AC 7A            [ 4]  150 	ld	a, d
   22AD D6 61         [ 7]  151 	sub	a, #0x61
   22AF 38 08         [12]  152 	jr	C,00103$
   22B1 CB 45         [ 8]  153 	bit	0, l
   22B3 20 04         [12]  154 	jr	NZ,00103$
                            155 ;src/redefine.c:65: ascii = ascii - 32;
   22B5 7A            [ 4]  156 	ld	a, d
   22B6 C6 E0         [ 7]  157 	add	a, #0xe0
   22B8 57            [ 4]  158 	ld	d, a
   22B9                     159 00103$:
                            160 ;src/redefine.c:67: key = u_map_char_to_key(ascii);
   22B9 C5            [11]  161 	push	bc
   22BA D5            [11]  162 	push	de
   22BB D5            [11]  163 	push	de
   22BC 33            [ 6]  164 	inc	sp
   22BD CD 6C 2B      [17]  165 	call	_u_map_char_to_key
   22C0 33            [ 6]  166 	inc	sp
   22C1 D1            [10]  167 	pop	de
   22C2 C1            [10]  168 	pop	bc
   22C3 18 5E         [12]  169 	jr	00122$
   22C5                     170 00121$:
                            171 ;src/redefine.c:71: if (cpct_isKeyPressed(Key_Esc))
   22C5 C5            [11]  172 	push	bc
   22C6 D5            [11]  173 	push	de
   22C7 21 08 04      [10]  174 	ld	hl, #0x0408
   22CA CD 16 8D      [17]  175 	call	_cpct_isKeyPressed
   22CD D1            [10]  176 	pop	de
   22CE C1            [10]  177 	pop	bc
   22CF 7D            [ 4]  178 	ld	a, l
   22D0 B7            [ 4]  179 	or	a, a
                            180 ;src/redefine.c:72: return;	
   22D1 C2 9F 23      [10]  181 	jp	NZ,00137$
                            182 ;src/redefine.c:73: else if (cpct_isKeyPressed(Key_CursorLeft))
   22D4 C5            [11]  183 	push	bc
   22D5 D5            [11]  184 	push	de
   22D6 21 01 01      [10]  185 	ld	hl, #0x0101
   22D9 CD 16 8D      [17]  186 	call	_cpct_isKeyPressed
   22DC D1            [10]  187 	pop	de
   22DD C1            [10]  188 	pop	bc
   22DE 7D            [ 4]  189 	ld	a, l
   22DF B7            [ 4]  190 	or	a, a
   22E0 28 05         [12]  191 	jr	Z,00115$
                            192 ;src/redefine.c:74: key = Key_CursorLeft;
   22E2 21 01 01      [10]  193 	ld	hl, #0x0101
   22E5 18 3C         [12]  194 	jr	00122$
   22E7                     195 00115$:
                            196 ;src/redefine.c:75: else if (cpct_isKeyPressed(Key_CursorRight))
   22E7 C5            [11]  197 	push	bc
   22E8 D5            [11]  198 	push	de
   22E9 21 00 02      [10]  199 	ld	hl, #0x0200
   22EC CD 16 8D      [17]  200 	call	_cpct_isKeyPressed
   22EF D1            [10]  201 	pop	de
   22F0 C1            [10]  202 	pop	bc
   22F1 7D            [ 4]  203 	ld	a, l
   22F2 B7            [ 4]  204 	or	a, a
   22F3 28 05         [12]  205 	jr	Z,00112$
                            206 ;src/redefine.c:76: key = Key_CursorRight;
   22F5 21 00 02      [10]  207 	ld	hl, #0x0200
   22F8 18 29         [12]  208 	jr	00122$
   22FA                     209 00112$:
                            210 ;src/redefine.c:77: else if (cpct_isKeyPressed(Key_CursorUp))
   22FA C5            [11]  211 	push	bc
   22FB D5            [11]  212 	push	de
   22FC 21 00 01      [10]  213 	ld	hl, #0x0100
   22FF CD 16 8D      [17]  214 	call	_cpct_isKeyPressed
   2302 D1            [10]  215 	pop	de
   2303 C1            [10]  216 	pop	bc
   2304 7D            [ 4]  217 	ld	a, l
   2305 B7            [ 4]  218 	or	a, a
   2306 28 05         [12]  219 	jr	Z,00109$
                            220 ;src/redefine.c:78: key = Key_CursorUp;
   2308 21 00 01      [10]  221 	ld	hl, #0x0100
   230B 18 16         [12]  222 	jr	00122$
   230D                     223 00109$:
                            224 ;src/redefine.c:79: else if (cpct_isKeyPressed(Key_CursorDown))
   230D C5            [11]  225 	push	bc
   230E D5            [11]  226 	push	de
   230F 21 00 04      [10]  227 	ld	hl, #0x0400
   2312 CD 16 8D      [17]  228 	call	_cpct_isKeyPressed
   2315 D1            [10]  229 	pop	de
   2316 C1            [10]  230 	pop	bc
   2317 7D            [ 4]  231 	ld	a, l
   2318 B7            [ 4]  232 	or	a, a
   2319 28 05         [12]  233 	jr	Z,00106$
                            234 ;src/redefine.c:80: key = Key_CursorDown;
   231B 21 00 04      [10]  235 	ld	hl, #0x0400
   231E 18 03         [12]  236 	jr	00122$
   2320                     237 00106$:
                            238 ;src/redefine.c:82: key = controls[0];
   2320 2A 70 A0      [16]  239 	ld	hl, (#_controls + 0)
   2323                     240 00122$:
                            241 ;src/redefine.c:85: if (!r_is_control_used(key)) {
   2323 E5            [11]  242 	push	hl
   2324 C5            [11]  243 	push	bc
   2325 D5            [11]  244 	push	de
   2326 E5            [11]  245 	push	hl
   2327 CD C7 25      [17]  246 	call	_r_is_control_used
   232A F1            [10]  247 	pop	af
   232B 7D            [ 4]  248 	ld	a, l
   232C D1            [10]  249 	pop	de
   232D C1            [10]  250 	pop	bc
   232E E1            [10]  251 	pop	hl
   232F CB 47         [ 8]  252 	bit	0, a
   2331 C2 87 22      [10]  253 	jp	NZ, 00127$
                            254 ;src/redefine.c:86: controls[current] = key;
   2334 DD 73 FE      [19]  255 	ld	-2 (ix), e
   2337 DD 36 FF 00   [19]  256 	ld	-1 (ix), #0x00
   233B DD CB FE 26   [23]  257 	sla	-2 (ix)
   233F DD CB FF 16   [23]  258 	rl	-1 (ix)
   2343 FD 21 70 A0   [14]  259 	ld	iy, #_controls
   2347 C5            [11]  260 	push	bc
   2348 DD 4E FE      [19]  261 	ld	c,-2 (ix)
   234B DD 46 FF      [19]  262 	ld	b,-1 (ix)
   234E FD 09         [15]  263 	add	iy, bc
   2350 C1            [10]  264 	pop	bc
   2351 FD 75 00      [19]  265 	ld	0 (iy), l
   2354 FD 74 01      [19]  266 	ld	1 (iy), h
                            267 ;src/redefine.c:87: ++current;
   2357 1C            [ 4]  268 	inc	e
                            269 ;src/redefine.c:88: cpct_waitVSYNC();
   2358 C5            [11]  270 	push	bc
   2359 D5            [11]  271 	push	de
   235A CD E3 90      [17]  272 	call	_cpct_waitVSYNC
   235D D1            [10]  273 	pop	de
   235E D5            [11]  274 	push	de
   235F 7B            [ 4]  275 	ld	a, e
   2360 F5            [11]  276 	push	af
   2361 33            [ 6]  277 	inc	sp
   2362 CD BB 23      [17]  278 	call	_h_draw_redefine
   2365 33            [ 6]  279 	inc	sp
   2366 21 E8 03      [10]  280 	ld	hl, #0x03e8
   2369 E5            [11]  281 	push	hl
   236A CD E4 2A      [17]  282 	call	_u_wait
   236D F1            [10]  283 	pop	af
   236E D1            [10]  284 	pop	de
   236F C1            [10]  285 	pop	bc
   2370 C3 87 22      [10]  286 	jp	00127$
   2373                     287 00129$:
                            288 ;src/redefine.c:94: u_wait(1000);
   2373 C5            [11]  289 	push	bc
   2374 21 E8 03      [10]  290 	ld	hl, #0x03e8
   2377 E5            [11]  291 	push	hl
   2378 CD E4 2A      [17]  292 	call	_u_wait
   237B F1            [10]  293 	pop	af
   237C C1            [10]  294 	pop	bc
                            295 ;src/redefine.c:96: for (u8 i = 0; i < 9; i++)
   237D 0E 00         [ 7]  296 	ld	c, #0x00
   237F                     297 00135$:
   237F 79            [ 4]  298 	ld	a, c
   2380 D6 09         [ 7]  299 	sub	a, #0x09
   2382 30 1B         [12]  300 	jr	NC,00137$
                            301 ;src/redefine.c:97: g_controls[i] = controls[i];
   2384 69            [ 4]  302 	ld	l, c
   2385 26 00         [ 7]  303 	ld	h, #0x00
   2387 29            [11]  304 	add	hl, hl
   2388 EB            [ 4]  305 	ex	de,hl
   2389 FD 21 54 A0   [14]  306 	ld	iy, #_g_controls
   238D FD 19         [15]  307 	add	iy, de
   238F 21 70 A0      [10]  308 	ld	hl, #_controls
   2392 19            [11]  309 	add	hl, de
   2393 5E            [ 7]  310 	ld	e, (hl)
   2394 23            [ 6]  311 	inc	hl
   2395 46            [ 7]  312 	ld	b, (hl)
   2396 FD 73 00      [19]  313 	ld	0 (iy), e
   2399 FD 70 01      [19]  314 	ld	1 (iy), b
                            315 ;src/redefine.c:96: for (u8 i = 0; i < 9; i++)
   239C 0C            [ 4]  316 	inc	c
   239D 18 E0         [12]  317 	jr	00135$
   239F                     318 00137$:
   239F DD F9         [10]  319 	ld	sp, ix
   23A1 DD E1         [14]  320 	pop	ix
   23A3 C9            [10]  321 	ret
   23A4                     322 _title_loc:
   23A4 01                  323 	.db #0x01	; 1
   23A5 08                  324 	.db #0x08	; 8
   23A6                     325 _redefine_loc:
   23A6 12                  326 	.db #0x12	; 18
   23A7 0F                  327 	.db #0x0f	; 15
   23A8                     328 _instruct_loc:
   23A8 01                  329 	.db #0x01	; 1
   23A9 1E                  330 	.db #0x1e	; 30
                            331 ;src/redefine.c:101: void r_stop(void) {
                            332 ;	---------------------------------
                            333 ; Function r_stop
                            334 ; ---------------------------------
   23AA                     335 _r_stop::
                            336 ;src/redefine.c:103: v_wipe_scr(true);
   23AA 3E 01         [ 7]  337 	ld	a, #0x01
   23AC F5            [11]  338 	push	af
   23AD 33            [ 6]  339 	inc	sp
   23AE CD 74 32      [17]  340 	call	_v_wipe_scr
   23B1 33            [ 6]  341 	inc	sp
                            342 ;src/redefine.c:104: v_clr_scr();
   23B2 CD CB 32      [17]  343 	call	_v_clr_scr
                            344 ;src/redefine.c:105: cpct_removeInterruptHandler();
   23B5 CD 85 8C      [17]  345 	call	_cpct_removeInterruptHandler
                            346 ;src/redefine.c:106: v_reset_timers();
   23B8 C3 A4 34      [10]  347 	jp  _v_reset_timers
                            348 ;src/redefine.c:110: static void h_draw_redefine(const control_t current) {
                            349 ;	---------------------------------
                            350 ; Function h_draw_redefine
                            351 ; ---------------------------------
   23BB                     352 _h_draw_redefine:
   23BB DD E5         [15]  353 	push	ix
   23BD DD 21 00 00   [14]  354 	ld	ix,#0
   23C1 DD 39         [15]  355 	add	ix,sp
   23C3 21 F3 FF      [10]  356 	ld	hl, #-13
   23C6 39            [11]  357 	add	hl, sp
   23C7 F9            [ 6]  358 	ld	sp, hl
                            359 ;src/redefine.c:112: u8 y = redefine_loc.y * LINE_P_H;
   23C8 3A A7 23      [13]  360 	ld	a, (#_redefine_loc + 1)
   23CB 4F            [ 4]  361 	ld	c, a
   23CC 87            [ 4]  362 	add	a, a
   23CD 81            [ 4]  363 	add	a, c
   23CE 87            [ 4]  364 	add	a, a
   23CF 4F            [ 4]  365 	ld	c, a
                            366 ;src/redefine.c:114: char key[2] = "", ascii;
   23D0 21 02 00      [10]  367 	ld	hl, #0x0002
   23D3 39            [11]  368 	add	hl, sp
   23D4 DD 75 FA      [19]  369 	ld	-6 (ix), l
   23D7 DD 74 FB      [19]  370 	ld	-5 (ix), h
   23DA 36 00         [10]  371 	ld	(hl), #0x00
   23DC DD 7E FA      [19]  372 	ld	a, -6 (ix)
   23DF C6 01         [ 7]  373 	add	a, #0x01
   23E1 DD 77 FE      [19]  374 	ld	-2 (ix), a
   23E4 DD 7E FB      [19]  375 	ld	a, -5 (ix)
   23E7 CE 00         [ 7]  376 	adc	a, #0x00
   23E9 DD 77 FF      [19]  377 	ld	-1 (ix), a
   23EC DD 6E FE      [19]  378 	ld	l,-2 (ix)
   23EF DD 66 FF      [19]  379 	ld	h,-1 (ix)
   23F2 36 00         [10]  380 	ld	(hl), #0x00
                            381 ;src/redefine.c:118: v_print_c(g_strings[50], title_loc.y * LINE_P_H, FONT_RED);
   23F4 3A A5 23      [13]  382 	ld	a, (#(_title_loc + 0x0001) + 0)
   23F7 5F            [ 4]  383 	ld	e, a
   23F8 87            [ 4]  384 	add	a, a
   23F9 83            [ 4]  385 	add	a, e
   23FA 87            [ 4]  386 	add	a, a
   23FB 47            [ 4]  387 	ld	b, a
   23FC ED 5B B6 69   [20]  388 	ld	de, (#_g_strings + 100)
   2400 C5            [11]  389 	push	bc
   2401 AF            [ 4]  390 	xor	a, a
   2402 F5            [11]  391 	push	af
   2403 33            [ 6]  392 	inc	sp
   2404 C5            [11]  393 	push	bc
   2405 33            [ 6]  394 	inc	sp
   2406 D5            [11]  395 	push	de
   2407 CD DC 32      [17]  396 	call	_v_print_c
   240A F1            [10]  397 	pop	af
   240B F1            [10]  398 	pop	af
   240C C1            [10]  399 	pop	bc
                            400 ;src/redefine.c:120: for (u8 i = KEY_UP; i < JOY_UP; i++) {
   240D DD 7E FA      [19]  401 	ld	a, -6 (ix)
   2410 DD 77 FC      [19]  402 	ld	-4 (ix), a
   2413 DD 7E FB      [19]  403 	ld	a, -5 (ix)
   2416 DD 77 FD      [19]  404 	ld	-3 (ix), a
   2419 DD 71 F7      [19]  405 	ld	-9 (ix), c
   241C DD 36 F3 00   [19]  406 	ld	-13 (ix), #0x00
   2420                     407 00115$:
   2420 DD 7E F3      [19]  408 	ld	a, -13 (ix)
   2423 D6 05         [ 7]  409 	sub	a, #0x05
   2425 D2 81 25      [10]  410 	jp	NC, 00113$
                            411 ;src/redefine.c:122: str = g_strings[i + 51];
   2428 DD 7E F3      [19]  412 	ld	a, -13 (ix)
   242B DD 77 F8      [19]  413 	ld	-8 (ix), a
   242E DD 36 F9 00   [19]  414 	ld	-7 (ix), #0x00
   2432 DD 7E F8      [19]  415 	ld	a, -8 (ix)
   2435 C6 33         [ 7]  416 	add	a, #0x33
   2437 6F            [ 4]  417 	ld	l, a
   2438 DD 7E F9      [19]  418 	ld	a, -7 (ix)
   243B CE 00         [ 7]  419 	adc	a, #0x00
   243D 67            [ 4]  420 	ld	h, a
   243E 29            [11]  421 	add	hl, hl
   243F 11 52 69      [10]  422 	ld	de, #_g_strings
   2442 19            [11]  423 	add	hl, de
   2443 4E            [ 7]  424 	ld	c, (hl)
   2444 23            [ 6]  425 	inc	hl
   2445 46            [ 7]  426 	ld	b, (hl)
                            427 ;src/redefine.c:123: col = i == current ? FONT_WHITE : FONT_BLUE;
   2446 DD 7E F3      [19]  428 	ld	a, -13 (ix)
   2449 DD 96 04      [19]  429 	sub	a, 4 (ix)
   244C 20 04         [12]  430 	jr	NZ,00119$
   244E 1E 02         [ 7]  431 	ld	e, #0x02
   2450 18 02         [12]  432 	jr	00120$
   2452                     433 00119$:
   2452 1E 01         [ 7]  434 	ld	e, #0x01
   2454                     435 00120$:
   2454 DD 73 F4      [19]  436 	ld	-12 (ix), e
                            437 ;src/redefine.c:124: v_print(str, redefine_loc.x, y, col);
   2457 21 A6 23      [10]  438 	ld	hl, #_redefine_loc + 0
   245A 56            [ 7]  439 	ld	d, (hl)
   245B DD 66 F4      [19]  440 	ld	h, -12 (ix)
   245E DD 6E F7      [19]  441 	ld	l, -9 (ix)
   2461 E5            [11]  442 	push	hl
   2462 D5            [11]  443 	push	de
   2463 33            [ 6]  444 	inc	sp
   2464 C5            [11]  445 	push	bc
   2465 CD 68 33      [17]  446 	call	_v_print
   2468 F1            [10]  447 	pop	af
   2469 F1            [10]  448 	pop	af
   246A 33            [ 6]  449 	inc	sp
                            450 ;src/redefine.c:125: v_print("     ", redefine_loc.x + 35, y, col);
   246B 3A A6 23      [13]  451 	ld	a, (#_redefine_loc + 0)
   246E C6 23         [ 7]  452 	add	a, #0x23
   2470 47            [ 4]  453 	ld	b, a
   2471 DD 66 F4      [19]  454 	ld	h, -12 (ix)
   2474 DD 6E F7      [19]  455 	ld	l, -9 (ix)
   2477 E5            [11]  456 	push	hl
   2478 C5            [11]  457 	push	bc
   2479 33            [ 6]  458 	inc	sp
   247A 21 C1 25      [10]  459 	ld	hl, #___str_1
   247D E5            [11]  460 	push	hl
   247E CD 68 33      [17]  461 	call	_v_print
   2481 F1            [10]  462 	pop	af
   2482 F1            [10]  463 	pop	af
   2483 33            [ 6]  464 	inc	sp
                            465 ;src/redefine.c:127: if (controls[i] == Key_CursorLeft) {
   2484 DD 6E F8      [19]  466 	ld	l,-8 (ix)
   2487 DD 66 F9      [19]  467 	ld	h,-7 (ix)
   248A 29            [11]  468 	add	hl, hl
   248B 11 70 A0      [10]  469 	ld	de, #_controls
   248E 19            [11]  470 	add	hl, de
   248F 7E            [ 7]  471 	ld	a, (hl)
   2490 DD 77 F8      [19]  472 	ld	-8 (ix), a
   2493 23            [ 6]  473 	inc	hl
   2494 7E            [ 7]  474 	ld	a, (hl)
   2495 DD 77 F9      [19]  475 	ld	-7 (ix), a
   2498 DD 7E F8      [19]  476 	ld	a, -8 (ix)
   249B 3D            [ 4]  477 	dec	a
   249C 20 23         [12]  478 	jr	NZ,00111$
   249E DD 7E F9      [19]  479 	ld	a, -7 (ix)
   24A1 3D            [ 4]  480 	dec	a
   24A2 20 1D         [12]  481 	jr	NZ,00111$
                            482 ;src/redefine.c:128: v_print(g_strings[64], redefine_loc.x + 35, y, col);
   24A4 3A A6 23      [13]  483 	ld	a, (#_redefine_loc + 0)
   24A7 C6 23         [ 7]  484 	add	a, #0x23
   24A9 57            [ 4]  485 	ld	d, a
   24AA ED 4B D2 69   [20]  486 	ld	bc, (#_g_strings + 128)
   24AE DD 66 F4      [19]  487 	ld	h, -12 (ix)
   24B1 DD 6E F7      [19]  488 	ld	l, -9 (ix)
   24B4 E5            [11]  489 	push	hl
   24B5 D5            [11]  490 	push	de
   24B6 33            [ 6]  491 	inc	sp
   24B7 C5            [11]  492 	push	bc
   24B8 CD 68 33      [17]  493 	call	_v_print
   24BB F1            [10]  494 	pop	af
   24BC F1            [10]  495 	pop	af
   24BD 33            [ 6]  496 	inc	sp
   24BE C3 73 25      [10]  497 	jp	00112$
   24C1                     498 00111$:
                            499 ;src/redefine.c:129: } else if (controls[i] == Key_CursorRight) {
   24C1 DD 7E F8      [19]  500 	ld	a, -8 (ix)
   24C4 B7            [ 4]  501 	or	a, a
   24C5 20 24         [12]  502 	jr	NZ,00108$
   24C7 DD 7E F9      [19]  503 	ld	a, -7 (ix)
   24CA D6 02         [ 7]  504 	sub	a, #0x02
   24CC 20 1D         [12]  505 	jr	NZ,00108$
                            506 ;src/redefine.c:130: v_print(g_strings[65], redefine_loc.x + 35, y, col);
   24CE 3A A6 23      [13]  507 	ld	a, (#_redefine_loc + 0)
   24D1 C6 23         [ 7]  508 	add	a, #0x23
   24D3 5F            [ 4]  509 	ld	e, a
   24D4 ED 4B D4 69   [20]  510 	ld	bc, (#_g_strings + 130)
   24D8 DD 7E F4      [19]  511 	ld	a, -12 (ix)
   24DB F5            [11]  512 	push	af
   24DC 33            [ 6]  513 	inc	sp
   24DD DD 56 F7      [19]  514 	ld	d, -9 (ix)
   24E0 D5            [11]  515 	push	de
   24E1 C5            [11]  516 	push	bc
   24E2 CD 68 33      [17]  517 	call	_v_print
   24E5 F1            [10]  518 	pop	af
   24E6 F1            [10]  519 	pop	af
   24E7 33            [ 6]  520 	inc	sp
   24E8 C3 73 25      [10]  521 	jp	00112$
   24EB                     522 00108$:
                            523 ;src/redefine.c:131: } else if (controls[i] == Key_CursorUp) {
   24EB DD 7E F8      [19]  524 	ld	a, -8 (ix)
   24EE B7            [ 4]  525 	or	a, a
   24EF 20 22         [12]  526 	jr	NZ,00105$
   24F1 DD 7E F9      [19]  527 	ld	a, -7 (ix)
   24F4 3D            [ 4]  528 	dec	a
   24F5 20 1C         [12]  529 	jr	NZ,00105$
                            530 ;src/redefine.c:132: v_print(g_strings[62], redefine_loc.x + 35, y, col);
   24F7 3A A6 23      [13]  531 	ld	a, (#_redefine_loc + 0)
   24FA C6 23         [ 7]  532 	add	a, #0x23
   24FC 57            [ 4]  533 	ld	d, a
   24FD ED 4B CE 69   [20]  534 	ld	bc, (#_g_strings + 124)
   2501 DD 66 F4      [19]  535 	ld	h, -12 (ix)
   2504 DD 6E F7      [19]  536 	ld	l, -9 (ix)
   2507 E5            [11]  537 	push	hl
   2508 D5            [11]  538 	push	de
   2509 33            [ 6]  539 	inc	sp
   250A C5            [11]  540 	push	bc
   250B CD 68 33      [17]  541 	call	_v_print
   250E F1            [10]  542 	pop	af
   250F F1            [10]  543 	pop	af
   2510 33            [ 6]  544 	inc	sp
   2511 18 60         [12]  545 	jr	00112$
   2513                     546 00105$:
                            547 ;src/redefine.c:133: } else if (controls[i] == Key_CursorDown) {
   2513 DD 7E F8      [19]  548 	ld	a, -8 (ix)
   2516 B7            [ 4]  549 	or	a, a
   2517 20 23         [12]  550 	jr	NZ,00102$
   2519 DD 7E F9      [19]  551 	ld	a, -7 (ix)
   251C D6 04         [ 7]  552 	sub	a, #0x04
   251E 20 1C         [12]  553 	jr	NZ,00102$
                            554 ;src/redefine.c:134: v_print(g_strings[63], redefine_loc.x + 35, y, col);
   2520 3A A6 23      [13]  555 	ld	a, (#_redefine_loc + 0)
   2523 C6 23         [ 7]  556 	add	a, #0x23
   2525 57            [ 4]  557 	ld	d, a
   2526 ED 4B D0 69   [20]  558 	ld	bc, (#_g_strings + 126)
   252A DD 66 F4      [19]  559 	ld	h, -12 (ix)
   252D DD 6E F7      [19]  560 	ld	l, -9 (ix)
   2530 E5            [11]  561 	push	hl
   2531 D5            [11]  562 	push	de
   2532 33            [ 6]  563 	inc	sp
   2533 C5            [11]  564 	push	bc
   2534 CD 68 33      [17]  565 	call	_v_print
   2537 F1            [10]  566 	pop	af
   2538 F1            [10]  567 	pop	af
   2539 33            [ 6]  568 	inc	sp
   253A 18 37         [12]  569 	jr	00112$
   253C                     570 00102$:
                            571 ;src/redefine.c:136: ascii = u_map_key_to_char(controls[i]);
   253C DD 6E F8      [19]  572 	ld	l,-8 (ix)
   253F DD 66 F9      [19]  573 	ld	h,-7 (ix)
   2542 E5            [11]  574 	push	hl
   2543 CD 4B 2C      [17]  575 	call	_u_map_key_to_char
   2546 F1            [10]  576 	pop	af
   2547 4D            [ 4]  577 	ld	c, l
                            578 ;src/redefine.c:137: key[0] = ascii;
   2548 DD 6E FA      [19]  579 	ld	l,-6 (ix)
   254B DD 66 FB      [19]  580 	ld	h,-5 (ix)
   254E 71            [ 7]  581 	ld	(hl), c
                            582 ;src/redefine.c:138: key[1] = '\0';
   254F DD 6E FE      [19]  583 	ld	l,-2 (ix)
   2552 DD 66 FF      [19]  584 	ld	h,-1 (ix)
   2555 36 00         [10]  585 	ld	(hl), #0x00
                            586 ;src/redefine.c:139: v_print(key, redefine_loc.x + 43, y, col);
   2557 3A A6 23      [13]  587 	ld	a, (#_redefine_loc + 0)
   255A C6 2B         [ 7]  588 	add	a, #0x2b
   255C 57            [ 4]  589 	ld	d, a
   255D DD 4E FC      [19]  590 	ld	c,-4 (ix)
   2560 DD 46 FD      [19]  591 	ld	b,-3 (ix)
   2563 DD 66 F4      [19]  592 	ld	h, -12 (ix)
   2566 DD 6E F7      [19]  593 	ld	l, -9 (ix)
   2569 E5            [11]  594 	push	hl
   256A D5            [11]  595 	push	de
   256B 33            [ 6]  596 	inc	sp
   256C C5            [11]  597 	push	bc
   256D CD 68 33      [17]  598 	call	_v_print
   2570 F1            [10]  599 	pop	af
   2571 F1            [10]  600 	pop	af
   2572 33            [ 6]  601 	inc	sp
   2573                     602 00112$:
                            603 ;src/redefine.c:142: y += LINE_P_H * 2;
   2573 DD 7E F7      [19]  604 	ld	a, -9 (ix)
   2576 C6 0C         [ 7]  605 	add	a, #0x0c
   2578 DD 77 F7      [19]  606 	ld	-9 (ix), a
                            607 ;src/redefine.c:120: for (u8 i = KEY_UP; i < JOY_UP; i++) {
   257B DD 34 F3      [23]  608 	inc	-13 (ix)
   257E C3 20 24      [10]  609 	jp	00115$
   2581                     610 00113$:
                            611 ;src/redefine.c:145: str = g_strings[current + 56];
   2581 DD 4E 04      [19]  612 	ld	c, 4 (ix)
   2584 06 00         [ 7]  613 	ld	b, #0x00
   2586 21 38 00      [10]  614 	ld	hl, #0x0038
   2589 09            [11]  615 	add	hl, bc
   258A 29            [11]  616 	add	hl, hl
   258B 11 52 69      [10]  617 	ld	de, #_g_strings
   258E 19            [11]  618 	add	hl, de
   258F 4E            [ 7]  619 	ld	c, (hl)
   2590 23            [ 6]  620 	inc	hl
   2591 46            [ 7]  621 	ld	b, (hl)
                            622 ;src/redefine.c:146: v_print_c(str, instruct_loc.y * LINE_P_H, FONT_RED);
   2592 3A A9 23      [13]  623 	ld	a, (#(_instruct_loc + 0x0001) + 0)
   2595 5F            [ 4]  624 	ld	e, a
   2596 87            [ 4]  625 	add	a, a
   2597 83            [ 4]  626 	add	a, e
   2598 87            [ 4]  627 	add	a, a
   2599 57            [ 4]  628 	ld	d, a
   259A AF            [ 4]  629 	xor	a, a
   259B F5            [11]  630 	push	af
   259C 33            [ 6]  631 	inc	sp
   259D D5            [11]  632 	push	de
   259E 33            [ 6]  633 	inc	sp
   259F C5            [11]  634 	push	bc
   25A0 CD DC 32      [17]  635 	call	_v_print_c
   25A3 F1            [10]  636 	pop	af
   25A4 F1            [10]  637 	pop	af
                            638 ;src/redefine.c:147: str = g_strings[66];
   25A5 ED 4B D6 69   [20]  639 	ld	bc, (#_g_strings + 132)
                            640 ;src/redefine.c:148: v_print_c(str, (instruct_loc.y + 2) * LINE_P_H, FONT_RED);
   25A9 3A A9 23      [13]  641 	ld	a, (#(_instruct_loc + 0x0001) + 0)
   25AC C6 02         [ 7]  642 	add	a, #0x02
   25AE 5F            [ 4]  643 	ld	e, a
   25AF 87            [ 4]  644 	add	a, a
   25B0 83            [ 4]  645 	add	a, e
   25B1 87            [ 4]  646 	add	a, a
   25B2 57            [ 4]  647 	ld	d, a
   25B3 AF            [ 4]  648 	xor	a, a
   25B4 F5            [11]  649 	push	af
   25B5 33            [ 6]  650 	inc	sp
   25B6 D5            [11]  651 	push	de
   25B7 33            [ 6]  652 	inc	sp
   25B8 C5            [11]  653 	push	bc
   25B9 CD DC 32      [17]  654 	call	_v_print_c
   25BC DD F9         [10]  655 	ld	sp,ix
   25BE DD E1         [14]  656 	pop	ix
   25C0 C9            [10]  657 	ret
   25C1                     658 ___str_1:
   25C1 20 20 20 20 20      659 	.ascii "     "
   25C6 00                  660 	.db 0x00
                            661 ;src/redefine.c:152: static bool r_is_control_used(const cpct_keyID control) {
                            662 ;	---------------------------------
                            663 ; Function r_is_control_used
                            664 ; ---------------------------------
   25C7                     665 _r_is_control_used:
   25C7 DD E5         [15]  666 	push	ix
   25C9 DD 21 00 00   [14]  667 	ld	ix,#0
   25CD DD 39         [15]  668 	add	ix,sp
                            669 ;src/redefine.c:154: for (control_t i = KEY_UP; i < JOY_UP; i++) {
   25CF 0E 00         [ 7]  670 	ld	c, #0x00
   25D1                     671 00105$:
   25D1 79            [ 4]  672 	ld	a, c
   25D2 D6 05         [ 7]  673 	sub	a, #0x05
   25D4 30 1E         [12]  674 	jr	NC,00103$
                            675 ;src/redefine.c:155: if (controls[i] == control)
   25D6 69            [ 4]  676 	ld	l, c
   25D7 26 00         [ 7]  677 	ld	h, #0x00
   25D9 29            [11]  678 	add	hl, hl
   25DA 11 70 A0      [10]  679 	ld	de, #_controls
   25DD 19            [11]  680 	add	hl, de
   25DE 5E            [ 7]  681 	ld	e, (hl)
   25DF 23            [ 6]  682 	inc	hl
   25E0 56            [ 7]  683 	ld	d, (hl)
   25E1 DD 7E 04      [19]  684 	ld	a, 4 (ix)
   25E4 93            [ 4]  685 	sub	a, e
   25E5 20 0A         [12]  686 	jr	NZ,00106$
   25E7 DD 7E 05      [19]  687 	ld	a, 5 (ix)
   25EA 92            [ 4]  688 	sub	a, d
   25EB 20 04         [12]  689 	jr	NZ,00106$
                            690 ;src/redefine.c:156: return true;
   25ED 2E 01         [ 7]  691 	ld	l, #0x01
   25EF 18 05         [12]  692 	jr	00107$
   25F1                     693 00106$:
                            694 ;src/redefine.c:154: for (control_t i = KEY_UP; i < JOY_UP; i++) {
   25F1 0C            [ 4]  695 	inc	c
   25F2 18 DD         [12]  696 	jr	00105$
   25F4                     697 00103$:
                            698 ;src/redefine.c:159: return false;
   25F4 2E 00         [ 7]  699 	ld	l, #0x00
   25F6                     700 00107$:
   25F6 DD E1         [14]  701 	pop	ix
   25F8 C9            [10]  702 	ret
                            703 	.area _CODE
                            704 	.area _INITIALIZER
                            705 	.area _CABS (ABS)
