                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module utilities
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _cpct_getRandom_glfsr16_u8
                             12 	.globl _cpct_getRandom_lcg_u8
                             13 	.globl _cpct_isAnyKeyPressed
                             14 	.globl _cpct_isKeyPressed
                             15 	.globl _cpct_scanKeyboard_f
                             16 	.globl _cpct_scanKeyboard
                             17 	.globl _cpct_memset
                             18 	.globl _g_clock
                             19 	.globl _g_clock_on
                             20 	.globl _u_wait_kp
                             21 	.globl _u_power_2
                             22 	.globl _u_wait_for_key
                             23 	.globl _u_wait
                             24 	.globl _u_get_width
                             25 	.globl _u_get_random
                             26 	.globl _u_get_xy
                             27 	.globl _u_map_char_to_key
                             28 	.globl _u_map_key_to_char
                             29 	.globl _u_get_delta
                             30 	.globl _u_bounds_delta_check
                             31 	.globl _u_bounds_check
                             32 	.globl _u_clear_input
                             33 	.globl _u_clock_interrupt
                             34 	.globl _u_reset_clock
                             35 	.globl _u_check_collide
                             36 	.globl _u_sort_hiscores
                             37 ;--------------------------------------------------------
                             38 ; special function registers
                             39 ;--------------------------------------------------------
                             40 ;--------------------------------------------------------
                             41 ; ram data
                             42 ;--------------------------------------------------------
                             43 	.area _DATA
   A084                      44 _g_clock_on::
   A084                      45 	.ds 1
   A085                      46 _u_clock_interrupt_count_1_315:
   A085                      47 	.ds 1
                             48 ;--------------------------------------------------------
                             49 ; ram data
                             50 ;--------------------------------------------------------
                             51 	.area _INITIALIZED
   A293                      52 _g_clock::
   A293                      53 	.ds 4
                             54 ;--------------------------------------------------------
                             55 ; absolute external ram data
                             56 ;--------------------------------------------------------
                             57 	.area _DABS (ABS)
                             58 ;--------------------------------------------------------
                             59 ; global & static initialisations
                             60 ;--------------------------------------------------------
                             61 	.area _HOME
                             62 	.area _GSINIT
                             63 	.area _GSFINAL
                             64 	.area _GSINIT
                             65 ;src/lib/utilities.c:276: static u8 count = 0;
   A319 FD 21 85 A0   [14]   66 	ld	iy, #_u_clock_interrupt_count_1_315
   A31D FD 36 00 00   [19]   67 	ld	0 (iy), #0x00
                             68 ;--------------------------------------------------------
                             69 ; Home
                             70 ;--------------------------------------------------------
                             71 	.area _HOME
                             72 	.area _HOME
                             73 ;--------------------------------------------------------
                             74 ; code
                             75 ;--------------------------------------------------------
                             76 	.area _CODE
                             77 ;src/lib/utilities.c:28: void u_wait_kp(void) {
                             78 ;	---------------------------------
                             79 ; Function u_wait_kp
                             80 ; ---------------------------------
   2AA5                      81 _u_wait_kp::
                             82 ;src/lib/utilities.c:30: bool kp = false;
   2AA5 3E 00         [ 7]   83 	ld	a, #0x00
                             84 ;src/lib/utilities.c:31: while (!kp) {
   2AA7                      85 00101$:
   2AA7 CB 47         [ 8]   86 	bit	0, a
   2AA9 C0            [11]   87 	ret	NZ
                             88 ;src/lib/utilities.c:32: cpct_scanKeyboard();
   2AAA CD 2C 92      [17]   89 	call	_cpct_scanKeyboard
                             90 ;src/lib/utilities.c:33: kp = cpct_isAnyKeyPressed();
   2AAD CD 60 90      [17]   91 	call	_cpct_isAnyKeyPressed
   2AB0 AF            [ 4]   92 	xor	a, a
   2AB1 BD            [ 4]   93 	cp	a, l
   2AB2 17            [ 4]   94 	rla
   2AB3 18 F2         [12]   95 	jr	00101$
                             96 ;src/lib/utilities.c:38: inline u8 u_power_2(const u8 pow) {
                             97 ;	---------------------------------
                             98 ; Function u_power_2
                             99 ; ---------------------------------
   2AB5                     100 _u_power_2::
                            101 ;src/lib/utilities.c:40: u8 result = 1;
                            102 ;src/lib/utilities.c:42: for (u8 i = 0; i < pow; i++)
   2AB5 01 01 00      [10]  103 	ld	bc,#0x0001
   2AB8                     104 00103$:
   2AB8 21 02 00      [10]  105 	ld	hl, #2
   2ABB 39            [11]  106 	add	hl, sp
   2ABC 78            [ 4]  107 	ld	a, b
   2ABD 96            [ 7]  108 	sub	a, (hl)
   2ABE 30 05         [12]  109 	jr	NC,00101$
                            110 ;src/lib/utilities.c:43: result *= 2;
   2AC0 CB 21         [ 8]  111 	sla	c
                            112 ;src/lib/utilities.c:42: for (u8 i = 0; i < pow; i++)
   2AC2 04            [ 4]  113 	inc	b
   2AC3 18 F3         [12]  114 	jr	00103$
   2AC5                     115 00101$:
                            116 ;src/lib/utilities.c:45: return result;
   2AC5 69            [ 4]  117 	ld	l, c
   2AC6 C9            [10]  118 	ret
                            119 ;src/lib/utilities.c:50: void u_wait_for_key(cpct_keyID key) {
                            120 ;	---------------------------------
                            121 ; Function u_wait_for_key
                            122 ; ---------------------------------
   2AC7                     123 _u_wait_for_key::
                            124 ;src/lib/utilities.c:52: do
   2AC7                     125 00101$:
                            126 ;src/lib/utilities.c:53: cpct_scanKeyboard_f();
   2AC7 CD AC 8C      [17]  127 	call	_cpct_scanKeyboard_f
                            128 ;src/lib/utilities.c:54: while(!cpct_isKeyPressed(key));
   2ACA C1            [10]  129 	pop	bc
   2ACB E1            [10]  130 	pop	hl
   2ACC E5            [11]  131 	push	hl
   2ACD C5            [11]  132 	push	bc
   2ACE CD 16 8D      [17]  133 	call	_cpct_isKeyPressed
   2AD1 7D            [ 4]  134 	ld	a, l
   2AD2 B7            [ 4]  135 	or	a, a
   2AD3 28 F2         [12]  136 	jr	Z,00101$
                            137 ;src/lib/utilities.c:56: do
   2AD5                     138 00104$:
                            139 ;src/lib/utilities.c:57: cpct_scanKeyboard_f();
   2AD5 CD AC 8C      [17]  140 	call	_cpct_scanKeyboard_f
                            141 ;src/lib/utilities.c:58: while(cpct_isKeyPressed(key));
   2AD8 C1            [10]  142 	pop	bc
   2AD9 E1            [10]  143 	pop	hl
   2ADA E5            [11]  144 	push	hl
   2ADB C5            [11]  145 	push	bc
   2ADC CD 16 8D      [17]  146 	call	_cpct_isKeyPressed
   2ADF 7D            [ 4]  147 	ld	a, l
   2AE0 B7            [ 4]  148 	or	a, a
   2AE1 20 F2         [12]  149 	jr	NZ,00104$
   2AE3 C9            [10]  150 	ret
                            151 ;src/lib/utilities.c:62: void u_wait(const u16 n) {
                            152 ;	---------------------------------
                            153 ; Function u_wait
                            154 ; ---------------------------------
   2AE4                     155 _u_wait::
                            156 ;src/lib/utilities.c:64: for (u16 i = 0; i < n; i++)
   2AE4 01 00 00      [10]  157 	ld	bc, #0x0000
   2AE7                     158 00103$:
   2AE7 21 02 00      [10]  159 	ld	hl, #2
   2AEA 39            [11]  160 	add	hl, sp
   2AEB 79            [ 4]  161 	ld	a, c
   2AEC 96            [ 7]  162 	sub	a, (hl)
   2AED 78            [ 4]  163 	ld	a, b
   2AEE 23            [ 6]  164 	inc	hl
   2AEF 9E            [ 7]  165 	sbc	a, (hl)
   2AF0 D0            [11]  166 	ret	NC
                            167 ;src/lib/utilities.c:65: __asm__("NOP");
   2AF1 00            [ 4]  168 	NOP
                            169 ;src/lib/utilities.c:64: for (u16 i = 0; i < n; i++)
   2AF2 03            [ 6]  170 	inc	bc
   2AF3 18 F2         [12]  171 	jr	00103$
                            172 ;src/lib/utilities.c:69: u8 u_get_width(const u32 score) {
                            173 ;	---------------------------------
                            174 ; Function u_get_width
                            175 ; ---------------------------------
   2AF5                     176 _u_get_width::
   2AF5 DD E5         [15]  177 	push	ix
   2AF7 DD 21 00 00   [14]  178 	ld	ix,#0
   2AFB DD 39         [15]  179 	add	ix,sp
   2AFD 3B            [ 6]  180 	dec	sp
                            181 ;src/lib/utilities.c:72: u32 num = score;
   2AFE DD 4E 04      [19]  182 	ld	c, 4 (ix)
   2B01 DD 46 05      [19]  183 	ld	b, 5 (ix)
   2B04 DD 5E 06      [19]  184 	ld	e, 6 (ix)
   2B07 DD 56 07      [19]  185 	ld	d, 7 (ix)
                            186 ;src/lib/utilities.c:74: do {
   2B0A DD 36 FF 00   [19]  187 	ld	-1 (ix), #0x00
   2B0E                     188 00101$:
                            189 ;src/lib/utilities.c:75: num /= 10;
   2B0E 21 00 00      [10]  190 	ld	hl, #0x0000
   2B11 E5            [11]  191 	push	hl
   2B12 21 0A 00      [10]  192 	ld	hl, #0x000a
   2B15 E5            [11]  193 	push	hl
   2B16 D5            [11]  194 	push	de
   2B17 C5            [11]  195 	push	bc
   2B18 CD 9D A2      [17]  196 	call	__divulong
   2B1B F1            [10]  197 	pop	af
   2B1C F1            [10]  198 	pop	af
   2B1D F1            [10]  199 	pop	af
   2B1E F1            [10]  200 	pop	af
   2B1F 4D            [ 4]  201 	ld	c, l
   2B20 44            [ 4]  202 	ld	b, h
                            203 ;src/lib/utilities.c:76: ++width;
   2B21 DD 34 FF      [23]  204 	inc	-1 (ix)
                            205 ;src/lib/utilities.c:77: } while (num != 0);
   2B24 7A            [ 4]  206 	ld	a, d
   2B25 B3            [ 4]  207 	or	a, e
   2B26 B0            [ 4]  208 	or	a, b
   2B27 B1            [ 4]  209 	or	a,c
   2B28 20 E4         [12]  210 	jr	NZ,00101$
                            211 ;src/lib/utilities.c:79: return width;
   2B2A DD 6E FF      [19]  212 	ld	l, -1 (ix)
   2B2D 33            [ 6]  213 	inc	sp
   2B2E DD E1         [14]  214 	pop	ix
   2B30 C9            [10]  215 	ret
                            216 ;src/lib/utilities.c:83: u8 u_get_random(const u8 max) {
                            217 ;	---------------------------------
                            218 ; Function u_get_random
                            219 ; ---------------------------------
   2B31                     220 _u_get_random::
                            221 ;src/lib/utilities.c:85: bool finished = false;
   2B31 06 00         [ 7]  222 	ld	b, #0x00
                            223 ;src/lib/utilities.c:86: u8 num = max;
   2B33 21 02 00      [10]  224 	ld	hl, #2+0
   2B36 39            [11]  225 	add	hl, sp
   2B37 4E            [ 7]  226 	ld	c, (hl)
                            227 ;src/lib/utilities.c:88: while (!finished) {
   2B38                     228 00101$:
   2B38 CB 40         [ 8]  229 	bit	0, b
   2B3A 20 13         [12]  230 	jr	NZ,00103$
                            231 ;src/lib/utilities.c:89: num = cpct_getRandom_lcg_u8(cpct_getRandom_glfsr16_u8());
   2B3C CD 4B 91      [17]  232 	call	_cpct_getRandom_glfsr16_u8
   2B3F CD 4F 90      [17]  233 	call	_cpct_getRandom_lcg_u8
   2B42 4D            [ 4]  234 	ld	c, l
                            235 ;src/lib/utilities.c:90: finished = num < max;
   2B43 21 02 00      [10]  236 	ld	hl, #2
   2B46 39            [11]  237 	add	hl, sp
   2B47 79            [ 4]  238 	ld	a, c
   2B48 96            [ 7]  239 	sub	a, (hl)
   2B49 3E 00         [ 7]  240 	ld	a, #0x00
   2B4B 17            [ 4]  241 	rla
   2B4C 47            [ 4]  242 	ld	b, a
   2B4D 18 E9         [12]  243 	jr	00101$
   2B4F                     244 00103$:
                            245 ;src/lib/utilities.c:93: return num;
   2B4F 69            [ 4]  246 	ld	l, c
   2B50 C9            [10]  247 	ret
                            248 ;src/lib/utilities.c:97: inline u16 u_get_xy(const i16 x, const i16 y) {
                            249 ;	---------------------------------
                            250 ; Function u_get_xy
                            251 ; ---------------------------------
   2B51                     252 _u_get_xy::
                            253 ;src/lib/utilities.c:99: return x + (y * GRID_U_W);
   2B51 21 04 00      [10]  254 	ld	hl, #4
   2B54 39            [11]  255 	add	hl, sp
   2B55 4E            [ 7]  256 	ld	c, (hl)
   2B56 23            [ 6]  257 	inc	hl
   2B57 46            [ 7]  258 	ld	b, (hl)
   2B58 69            [ 4]  259 	ld	l, c
   2B59 60            [ 4]  260 	ld	h, b
   2B5A 29            [11]  261 	add	hl, hl
   2B5B 09            [11]  262 	add	hl, bc
   2B5C 29            [11]  263 	add	hl, hl
   2B5D 29            [11]  264 	add	hl, hl
   2B5E 29            [11]  265 	add	hl, hl
   2B5F 09            [11]  266 	add	hl, bc
   2B60 4D            [ 4]  267 	ld	c, l
   2B61 44            [ 4]  268 	ld	b, h
   2B62 21 02 00      [10]  269 	ld	hl, #2
   2B65 39            [11]  270 	add	hl, sp
   2B66 7E            [ 7]  271 	ld	a, (hl)
   2B67 23            [ 6]  272 	inc	hl
   2B68 66            [ 7]  273 	ld	h, (hl)
   2B69 6F            [ 4]  274 	ld	l, a
   2B6A 09            [11]  275 	add	hl, bc
   2B6B C9            [10]  276 	ret
                            277 ;src/lib/utilities.c:103: cpct_keyID u_map_char_to_key(const char key) {
                            278 ;	---------------------------------
                            279 ; Function u_map_char_to_key
                            280 ; ---------------------------------
   2B6C                     281 _u_map_char_to_key::
                            282 ;src/lib/utilities.c:105: switch (key) {
   2B6C FD 21 02 00   [14]  283 	ld	iy, #2
   2B70 FD 39         [15]  284 	add	iy, sp
   2B72 FD 7E 00      [19]  285 	ld	a, 0 (iy)
   2B75 D6 41         [ 7]  286 	sub	a, #0x41
   2B77 DA 47 2C      [10]  287 	jp	C, 00127$
   2B7A 3E 5A         [ 7]  288 	ld	a, #0x5a
   2B7C FD 96 00      [19]  289 	sub	a, 0 (iy)
   2B7F DA 47 2C      [10]  290 	jp	C, 00127$
   2B82 FD 7E 00      [19]  291 	ld	a, 0 (iy)
   2B85 C6 BF         [ 7]  292 	add	a, #0xbf
   2B87 4F            [ 4]  293 	ld	c, a
   2B88 06 00         [ 7]  294 	ld	b, #0x00
   2B8A 21 91 2B      [10]  295 	ld	hl, #00139$
   2B8D 09            [11]  296 	add	hl, bc
   2B8E 09            [11]  297 	add	hl, bc
   2B8F 09            [11]  298 	add	hl, bc
   2B90 E9            [ 4]  299 	jp	(hl)
   2B91                     300 00139$:
   2B91 C3 DF 2B      [10]  301 	jp	00101$
   2B94 C3 E3 2B      [10]  302 	jp	00102$
   2B97 C3 E7 2B      [10]  303 	jp	00103$
   2B9A C3 EB 2B      [10]  304 	jp	00104$
   2B9D C3 EF 2B      [10]  305 	jp	00105$
   2BA0 C3 F3 2B      [10]  306 	jp	00106$
   2BA3 C3 F7 2B      [10]  307 	jp	00107$
   2BA6 C3 FB 2B      [10]  308 	jp	00108$
   2BA9 C3 FF 2B      [10]  309 	jp	00109$
   2BAC C3 03 2C      [10]  310 	jp	00110$
   2BAF C3 07 2C      [10]  311 	jp	00111$
   2BB2 C3 0B 2C      [10]  312 	jp	00112$
   2BB5 C3 0F 2C      [10]  313 	jp	00113$
   2BB8 C3 13 2C      [10]  314 	jp	00114$
   2BBB C3 17 2C      [10]  315 	jp	00115$
   2BBE C3 1B 2C      [10]  316 	jp	00116$
   2BC1 C3 1F 2C      [10]  317 	jp	00117$
   2BC4 C3 23 2C      [10]  318 	jp	00118$
   2BC7 C3 27 2C      [10]  319 	jp	00119$
   2BCA C3 2B 2C      [10]  320 	jp	00120$
   2BCD C3 2F 2C      [10]  321 	jp	00121$
   2BD0 C3 33 2C      [10]  322 	jp	00122$
   2BD3 C3 37 2C      [10]  323 	jp	00123$
   2BD6 C3 3B 2C      [10]  324 	jp	00124$
   2BD9 C3 3F 2C      [10]  325 	jp	00125$
   2BDC C3 43 2C      [10]  326 	jp	00126$
                            327 ;src/lib/utilities.c:106: case 'A':
   2BDF                     328 00101$:
                            329 ;src/lib/utilities.c:107: return Key_A;
   2BDF 21 08 20      [10]  330 	ld	hl, #0x2008
   2BE2 C9            [10]  331 	ret
                            332 ;src/lib/utilities.c:108: case 'B':
   2BE3                     333 00102$:
                            334 ;src/lib/utilities.c:109: return Key_B;
   2BE3 21 06 40      [10]  335 	ld	hl, #0x4006
   2BE6 C9            [10]  336 	ret
                            337 ;src/lib/utilities.c:110: case 'C':
   2BE7                     338 00103$:
                            339 ;src/lib/utilities.c:111: return Key_C;
   2BE7 21 07 40      [10]  340 	ld	hl, #0x4007
   2BEA C9            [10]  341 	ret
                            342 ;src/lib/utilities.c:112: case 'D':
   2BEB                     343 00104$:
                            344 ;src/lib/utilities.c:113: return Key_D;
   2BEB 21 07 20      [10]  345 	ld	hl, #0x2007
   2BEE C9            [10]  346 	ret
                            347 ;src/lib/utilities.c:114: case 'E':
   2BEF                     348 00105$:
                            349 ;src/lib/utilities.c:115: return Key_E;
   2BEF 21 07 04      [10]  350 	ld	hl, #0x0407
   2BF2 C9            [10]  351 	ret
                            352 ;src/lib/utilities.c:116: case 'F':
   2BF3                     353 00106$:
                            354 ;src/lib/utilities.c:117: return Key_F;
   2BF3 21 06 20      [10]  355 	ld	hl, #0x2006
   2BF6 C9            [10]  356 	ret
                            357 ;src/lib/utilities.c:118: case 'G':
   2BF7                     358 00107$:
                            359 ;src/lib/utilities.c:119: return Key_G;
   2BF7 21 06 10      [10]  360 	ld	hl, #0x1006
   2BFA C9            [10]  361 	ret
                            362 ;src/lib/utilities.c:120: case 'H':
   2BFB                     363 00108$:
                            364 ;src/lib/utilities.c:121: return Key_H;
   2BFB 21 05 10      [10]  365 	ld	hl, #0x1005
   2BFE C9            [10]  366 	ret
                            367 ;src/lib/utilities.c:122: case 'I':
   2BFF                     368 00109$:
                            369 ;src/lib/utilities.c:123: return Key_I;
   2BFF 21 04 08      [10]  370 	ld	hl, #0x0804
   2C02 C9            [10]  371 	ret
                            372 ;src/lib/utilities.c:124: case 'J':
   2C03                     373 00110$:
                            374 ;src/lib/utilities.c:125: return Key_J;
   2C03 21 05 20      [10]  375 	ld	hl, #0x2005
   2C06 C9            [10]  376 	ret
                            377 ;src/lib/utilities.c:126: case 'K':
   2C07                     378 00111$:
                            379 ;src/lib/utilities.c:127: return Key_K;
   2C07 21 04 20      [10]  380 	ld	hl, #0x2004
   2C0A C9            [10]  381 	ret
                            382 ;src/lib/utilities.c:128: case 'L':
   2C0B                     383 00112$:
                            384 ;src/lib/utilities.c:129: return Key_L;
   2C0B 21 04 10      [10]  385 	ld	hl, #0x1004
   2C0E C9            [10]  386 	ret
                            387 ;src/lib/utilities.c:130: case 'M':
   2C0F                     388 00113$:
                            389 ;src/lib/utilities.c:131: return Key_M;
   2C0F 21 04 40      [10]  390 	ld	hl, #0x4004
   2C12 C9            [10]  391 	ret
                            392 ;src/lib/utilities.c:132: case 'N':
   2C13                     393 00114$:
                            394 ;src/lib/utilities.c:133: return Key_N;
   2C13 21 05 40      [10]  395 	ld	hl, #0x4005
   2C16 C9            [10]  396 	ret
                            397 ;src/lib/utilities.c:134: case 'O':
   2C17                     398 00115$:
                            399 ;src/lib/utilities.c:135: return Key_O;
   2C17 21 04 04      [10]  400 	ld	hl, #0x0404
   2C1A C9            [10]  401 	ret
                            402 ;src/lib/utilities.c:136: case 'P':
   2C1B                     403 00116$:
                            404 ;src/lib/utilities.c:137: return Key_P;
   2C1B 21 03 08      [10]  405 	ld	hl, #0x0803
   2C1E C9            [10]  406 	ret
                            407 ;src/lib/utilities.c:138: case 'Q':
   2C1F                     408 00117$:
                            409 ;src/lib/utilities.c:139: return Key_Q;
   2C1F 21 08 08      [10]  410 	ld	hl, #0x0808
   2C22 C9            [10]  411 	ret
                            412 ;src/lib/utilities.c:140: case 'R':
   2C23                     413 00118$:
                            414 ;src/lib/utilities.c:141: return Key_R;
   2C23 21 06 04      [10]  415 	ld	hl, #0x0406
   2C26 C9            [10]  416 	ret
                            417 ;src/lib/utilities.c:142: case 'S':
   2C27                     418 00119$:
                            419 ;src/lib/utilities.c:143: return Key_S;
   2C27 21 07 10      [10]  420 	ld	hl, #0x1007
   2C2A C9            [10]  421 	ret
                            422 ;src/lib/utilities.c:144: case 'T':
   2C2B                     423 00120$:
                            424 ;src/lib/utilities.c:145: return Key_T;
   2C2B 21 06 08      [10]  425 	ld	hl, #0x0806
   2C2E C9            [10]  426 	ret
                            427 ;src/lib/utilities.c:146: case 'U':
   2C2F                     428 00121$:
                            429 ;src/lib/utilities.c:147: return Key_U;
   2C2F 21 05 04      [10]  430 	ld	hl, #0x0405
   2C32 C9            [10]  431 	ret
                            432 ;src/lib/utilities.c:148: case 'V':
   2C33                     433 00122$:
                            434 ;src/lib/utilities.c:149: return Key_V;
   2C33 21 06 80      [10]  435 	ld	hl, #0x8006
   2C36 C9            [10]  436 	ret
                            437 ;src/lib/utilities.c:150: case 'W':
   2C37                     438 00123$:
                            439 ;src/lib/utilities.c:151: return Key_W;
   2C37 21 07 08      [10]  440 	ld	hl, #0x0807
   2C3A C9            [10]  441 	ret
                            442 ;src/lib/utilities.c:152: case 'X':
   2C3B                     443 00124$:
                            444 ;src/lib/utilities.c:153: return Key_X;
   2C3B 21 07 80      [10]  445 	ld	hl, #0x8007
   2C3E C9            [10]  446 	ret
                            447 ;src/lib/utilities.c:154: case 'Y':
   2C3F                     448 00125$:
                            449 ;src/lib/utilities.c:155: return Key_Y;
   2C3F 21 05 08      [10]  450 	ld	hl, #0x0805
   2C42 C9            [10]  451 	ret
                            452 ;src/lib/utilities.c:156: case 'Z':
   2C43                     453 00126$:
                            454 ;src/lib/utilities.c:157: return Key_Z;
   2C43 21 08 80      [10]  455 	ld	hl, #0x8008
   2C46 C9            [10]  456 	ret
                            457 ;src/lib/utilities.c:158: default:
   2C47                     458 00127$:
                            459 ;src/lib/utilities.c:159: return Key_Space;
   2C47 21 05 80      [10]  460 	ld	hl, #0x8005
                            461 ;src/lib/utilities.c:160: }
   2C4A C9            [10]  462 	ret
                            463 ;src/lib/utilities.c:164: char u_map_key_to_char(const cpct_keyID key) {
                            464 ;	---------------------------------
                            465 ; Function u_map_key_to_char
                            466 ; ---------------------------------
   2C4B                     467 _u_map_key_to_char::
   2C4B DD E5         [15]  468 	push	ix
   2C4D DD 21 00 00   [14]  469 	ld	ix,#0
   2C51 DD 39         [15]  470 	add	ix,sp
                            471 ;src/lib/utilities.c:166: switch (key) {
   2C53 DD 7E 04      [19]  472 	ld	a, 4 (ix)
   2C56 D6 06         [ 7]  473 	sub	a, #0x06
   2C58 20 08         [12]  474 	jr	NZ,00235$
   2C5A DD 7E 05      [19]  475 	ld	a, 5 (ix)
   2C5D D6 80         [ 7]  476 	sub	a, #0x80
   2C5F CA 2A 2E      [10]  477 	jp	Z,00122$
   2C62                     478 00235$:
   2C62 DD 7E 04      [19]  479 	ld	a, 4 (ix)
   2C65 D6 07         [ 7]  480 	sub	a, #0x07
   2C67 20 08         [12]  481 	jr	NZ,00236$
   2C69 DD 7E 05      [19]  482 	ld	a, 5 (ix)
   2C6C D6 80         [ 7]  483 	sub	a, #0x80
   2C6E CA 32 2E      [10]  484 	jp	Z,00124$
   2C71                     485 00236$:
   2C71 DD 7E 04      [19]  486 	ld	a, 4 (ix)
   2C74 D6 08         [ 7]  487 	sub	a, #0x08
   2C76 20 08         [12]  488 	jr	NZ,00237$
   2C78 DD 7E 05      [19]  489 	ld	a, 5 (ix)
   2C7B D6 80         [ 7]  490 	sub	a, #0x80
   2C7D CA 3A 2E      [10]  491 	jp	Z,00126$
   2C80                     492 00237$:
   2C80 DD 7E 04      [19]  493 	ld	a, 4 (ix)
   2C83 D6 04         [ 7]  494 	sub	a, #0x04
   2C85 20 08         [12]  495 	jr	NZ,00238$
   2C87 DD 7E 05      [19]  496 	ld	a, 5 (ix)
   2C8A D6 04         [ 7]  497 	sub	a, #0x04
   2C8C CA 0E 2E      [10]  498 	jp	Z,00115$
   2C8F                     499 00238$:
   2C8F DD 7E 04      [19]  500 	ld	a, 4 (ix)
   2C92 D6 05         [ 7]  501 	sub	a, #0x05
   2C94 20 08         [12]  502 	jr	NZ,00239$
   2C96 DD 7E 05      [19]  503 	ld	a, 5 (ix)
   2C99 D6 04         [ 7]  504 	sub	a, #0x04
   2C9B CA 26 2E      [10]  505 	jp	Z,00121$
   2C9E                     506 00239$:
   2C9E DD 7E 04      [19]  507 	ld	a, 4 (ix)
   2CA1 D6 06         [ 7]  508 	sub	a, #0x06
   2CA3 20 08         [12]  509 	jr	NZ,00240$
   2CA5 DD 7E 05      [19]  510 	ld	a, 5 (ix)
   2CA8 D6 04         [ 7]  511 	sub	a, #0x04
   2CAA CA 1A 2E      [10]  512 	jp	Z,00118$
   2CAD                     513 00240$:
   2CAD DD 7E 04      [19]  514 	ld	a, 4 (ix)
   2CB0 D6 07         [ 7]  515 	sub	a, #0x07
   2CB2 20 08         [12]  516 	jr	NZ,00241$
   2CB4 DD 7E 05      [19]  517 	ld	a, 5 (ix)
   2CB7 D6 04         [ 7]  518 	sub	a, #0x04
   2CB9 CA E6 2D      [10]  519 	jp	Z,00105$
   2CBC                     520 00241$:
   2CBC DD 7E 04      [19]  521 	ld	a, 4 (ix)
   2CBF D6 03         [ 7]  522 	sub	a, #0x03
   2CC1 20 08         [12]  523 	jr	NZ,00242$
   2CC3 DD 7E 05      [19]  524 	ld	a, 5 (ix)
   2CC6 D6 08         [ 7]  525 	sub	a, #0x08
   2CC8 CA 12 2E      [10]  526 	jp	Z,00116$
   2CCB                     527 00242$:
   2CCB DD 7E 04      [19]  528 	ld	a, 4 (ix)
   2CCE D6 04         [ 7]  529 	sub	a, #0x04
   2CD0 20 08         [12]  530 	jr	NZ,00243$
   2CD2 DD 7E 05      [19]  531 	ld	a, 5 (ix)
   2CD5 D6 08         [ 7]  532 	sub	a, #0x08
   2CD7 CA F6 2D      [10]  533 	jp	Z,00109$
   2CDA                     534 00243$:
   2CDA DD 7E 04      [19]  535 	ld	a, 4 (ix)
   2CDD D6 05         [ 7]  536 	sub	a, #0x05
   2CDF 20 08         [12]  537 	jr	NZ,00244$
   2CE1 DD 7E 05      [19]  538 	ld	a, 5 (ix)
   2CE4 D6 08         [ 7]  539 	sub	a, #0x08
   2CE6 CA 36 2E      [10]  540 	jp	Z,00125$
   2CE9                     541 00244$:
   2CE9 DD 7E 04      [19]  542 	ld	a, 4 (ix)
   2CEC D6 06         [ 7]  543 	sub	a, #0x06
   2CEE 20 08         [12]  544 	jr	NZ,00245$
   2CF0 DD 7E 05      [19]  545 	ld	a, 5 (ix)
   2CF3 D6 08         [ 7]  546 	sub	a, #0x08
   2CF5 CA 22 2E      [10]  547 	jp	Z,00120$
   2CF8                     548 00245$:
   2CF8 DD 7E 04      [19]  549 	ld	a, 4 (ix)
   2CFB D6 07         [ 7]  550 	sub	a, #0x07
   2CFD 20 08         [12]  551 	jr	NZ,00246$
   2CFF DD 7E 05      [19]  552 	ld	a, 5 (ix)
   2D02 D6 08         [ 7]  553 	sub	a, #0x08
   2D04 CA 2E 2E      [10]  554 	jp	Z,00123$
   2D07                     555 00246$:
   2D07 DD 7E 04      [19]  556 	ld	a, 4 (ix)
   2D0A D6 08         [ 7]  557 	sub	a, #0x08
   2D0C 20 08         [12]  558 	jr	NZ,00247$
   2D0E DD 7E 05      [19]  559 	ld	a, 5 (ix)
   2D11 D6 08         [ 7]  560 	sub	a, #0x08
   2D13 CA 16 2E      [10]  561 	jp	Z,00117$
   2D16                     562 00247$:
   2D16 DD 7E 04      [19]  563 	ld	a, 4 (ix)
   2D19 D6 04         [ 7]  564 	sub	a, #0x04
   2D1B 20 08         [12]  565 	jr	NZ,00248$
   2D1D DD 7E 05      [19]  566 	ld	a, 5 (ix)
   2D20 D6 10         [ 7]  567 	sub	a, #0x10
   2D22 CA 02 2E      [10]  568 	jp	Z,00112$
   2D25                     569 00248$:
   2D25 DD 7E 04      [19]  570 	ld	a, 4 (ix)
   2D28 D6 05         [ 7]  571 	sub	a, #0x05
   2D2A 20 08         [12]  572 	jr	NZ,00249$
   2D2C DD 7E 05      [19]  573 	ld	a, 5 (ix)
   2D2F D6 10         [ 7]  574 	sub	a, #0x10
   2D31 CA F2 2D      [10]  575 	jp	Z,00108$
   2D34                     576 00249$:
   2D34 DD 7E 04      [19]  577 	ld	a, 4 (ix)
   2D37 D6 06         [ 7]  578 	sub	a, #0x06
   2D39 20 08         [12]  579 	jr	NZ,00250$
   2D3B DD 7E 05      [19]  580 	ld	a, 5 (ix)
   2D3E D6 10         [ 7]  581 	sub	a, #0x10
   2D40 CA EE 2D      [10]  582 	jp	Z,00107$
   2D43                     583 00250$:
   2D43 DD 7E 04      [19]  584 	ld	a, 4 (ix)
   2D46 D6 07         [ 7]  585 	sub	a, #0x07
   2D48 20 08         [12]  586 	jr	NZ,00251$
   2D4A DD 7E 05      [19]  587 	ld	a, 5 (ix)
   2D4D D6 10         [ 7]  588 	sub	a, #0x10
   2D4F CA 1E 2E      [10]  589 	jp	Z,00119$
   2D52                     590 00251$:
   2D52 DD 7E 04      [19]  591 	ld	a, 4 (ix)
   2D55 D6 04         [ 7]  592 	sub	a, #0x04
   2D57 20 08         [12]  593 	jr	NZ,00252$
   2D59 DD 7E 05      [19]  594 	ld	a, 5 (ix)
   2D5C D6 20         [ 7]  595 	sub	a, #0x20
   2D5E CA FE 2D      [10]  596 	jp	Z,00111$
   2D61                     597 00252$:
   2D61 DD 7E 04      [19]  598 	ld	a, 4 (ix)
   2D64 D6 05         [ 7]  599 	sub	a, #0x05
   2D66 20 08         [12]  600 	jr	NZ,00253$
   2D68 DD 7E 05      [19]  601 	ld	a, 5 (ix)
   2D6B D6 20         [ 7]  602 	sub	a, #0x20
   2D6D CA FA 2D      [10]  603 	jp	Z,00110$
   2D70                     604 00253$:
   2D70 DD 7E 04      [19]  605 	ld	a, 4 (ix)
   2D73 D6 06         [ 7]  606 	sub	a, #0x06
   2D75 20 07         [12]  607 	jr	NZ,00254$
   2D77 DD 7E 05      [19]  608 	ld	a, 5 (ix)
   2D7A D6 20         [ 7]  609 	sub	a, #0x20
   2D7C 28 6C         [12]  610 	jr	Z,00106$
   2D7E                     611 00254$:
   2D7E DD 7E 04      [19]  612 	ld	a, 4 (ix)
   2D81 D6 07         [ 7]  613 	sub	a, #0x07
   2D83 20 07         [12]  614 	jr	NZ,00255$
   2D85 DD 7E 05      [19]  615 	ld	a, 5 (ix)
   2D88 D6 20         [ 7]  616 	sub	a, #0x20
   2D8A 28 56         [12]  617 	jr	Z,00104$
   2D8C                     618 00255$:
   2D8C DD 7E 04      [19]  619 	ld	a, 4 (ix)
   2D8F D6 08         [ 7]  620 	sub	a, #0x08
   2D91 20 07         [12]  621 	jr	NZ,00256$
   2D93 DD 7E 05      [19]  622 	ld	a, 5 (ix)
   2D96 D6 20         [ 7]  623 	sub	a, #0x20
   2D98 28 3B         [12]  624 	jr	Z,00101$
   2D9A                     625 00256$:
   2D9A DD 7E 04      [19]  626 	ld	a, 4 (ix)
   2D9D D6 04         [ 7]  627 	sub	a, #0x04
   2D9F 20 07         [12]  628 	jr	NZ,00257$
   2DA1 DD 7E 05      [19]  629 	ld	a, 5 (ix)
   2DA4 D6 40         [ 7]  630 	sub	a, #0x40
   2DA6 28 5E         [12]  631 	jr	Z,00113$
   2DA8                     632 00257$:
   2DA8 DD 7E 04      [19]  633 	ld	a, 4 (ix)
   2DAB D6 05         [ 7]  634 	sub	a, #0x05
   2DAD 20 07         [12]  635 	jr	NZ,00258$
   2DAF DD 7E 05      [19]  636 	ld	a, 5 (ix)
   2DB2 D6 40         [ 7]  637 	sub	a, #0x40
   2DB4 28 54         [12]  638 	jr	Z,00114$
   2DB6                     639 00258$:
   2DB6 DD 7E 04      [19]  640 	ld	a, 4 (ix)
   2DB9 D6 06         [ 7]  641 	sub	a, #0x06
   2DBB 20 07         [12]  642 	jr	NZ,00259$
   2DBD DD 7E 05      [19]  643 	ld	a, 5 (ix)
   2DC0 D6 40         [ 7]  644 	sub	a, #0x40
   2DC2 28 16         [12]  645 	jr	Z,00102$
   2DC4                     646 00259$:
   2DC4 DD 7E 04      [19]  647 	ld	a, 4 (ix)
   2DC7 D6 07         [ 7]  648 	sub	a, #0x07
   2DC9 20 73         [12]  649 	jr	NZ,00127$
   2DCB DD 7E 05      [19]  650 	ld	a, 5 (ix)
   2DCE D6 40         [ 7]  651 	sub	a, #0x40
   2DD0 28 0C         [12]  652 	jr	Z,00103$
   2DD2 C3 3E 2E      [10]  653 	jp	00127$
                            654 ;src/lib/utilities.c:167: case Key_A:
   2DD5                     655 00101$:
                            656 ;src/lib/utilities.c:168: return 'A';
   2DD5 2E 41         [ 7]  657 	ld	l, #0x41
   2DD7 C3 40 2E      [10]  658 	jp	00129$
                            659 ;src/lib/utilities.c:169: case Key_B:
   2DDA                     660 00102$:
                            661 ;src/lib/utilities.c:170: return 'B';
   2DDA 2E 42         [ 7]  662 	ld	l, #0x42
   2DDC 18 62         [12]  663 	jr	00129$
                            664 ;src/lib/utilities.c:171: case Key_C:
   2DDE                     665 00103$:
                            666 ;src/lib/utilities.c:172: return 'C';
   2DDE 2E 43         [ 7]  667 	ld	l, #0x43
   2DE0 18 5E         [12]  668 	jr	00129$
                            669 ;src/lib/utilities.c:173: case Key_D:
   2DE2                     670 00104$:
                            671 ;src/lib/utilities.c:174: return 'D';
   2DE2 2E 44         [ 7]  672 	ld	l, #0x44
   2DE4 18 5A         [12]  673 	jr	00129$
                            674 ;src/lib/utilities.c:175: case Key_E:
   2DE6                     675 00105$:
                            676 ;src/lib/utilities.c:176: return 'E';
   2DE6 2E 45         [ 7]  677 	ld	l, #0x45
   2DE8 18 56         [12]  678 	jr	00129$
                            679 ;src/lib/utilities.c:177: case Key_F:
   2DEA                     680 00106$:
                            681 ;src/lib/utilities.c:178: return 'F';
   2DEA 2E 46         [ 7]  682 	ld	l, #0x46
   2DEC 18 52         [12]  683 	jr	00129$
                            684 ;src/lib/utilities.c:179: case Key_G:
   2DEE                     685 00107$:
                            686 ;src/lib/utilities.c:180: return 'G';
   2DEE 2E 47         [ 7]  687 	ld	l, #0x47
   2DF0 18 4E         [12]  688 	jr	00129$
                            689 ;src/lib/utilities.c:181: case Key_H:
   2DF2                     690 00108$:
                            691 ;src/lib/utilities.c:182: return 'H';
   2DF2 2E 48         [ 7]  692 	ld	l, #0x48
   2DF4 18 4A         [12]  693 	jr	00129$
                            694 ;src/lib/utilities.c:183: case Key_I:
   2DF6                     695 00109$:
                            696 ;src/lib/utilities.c:184: return 'I';
   2DF6 2E 49         [ 7]  697 	ld	l, #0x49
   2DF8 18 46         [12]  698 	jr	00129$
                            699 ;src/lib/utilities.c:185: case Key_J:
   2DFA                     700 00110$:
                            701 ;src/lib/utilities.c:186: return 'J';
   2DFA 2E 4A         [ 7]  702 	ld	l, #0x4a
   2DFC 18 42         [12]  703 	jr	00129$
                            704 ;src/lib/utilities.c:187: case Key_K:
   2DFE                     705 00111$:
                            706 ;src/lib/utilities.c:188: return 'K';
   2DFE 2E 4B         [ 7]  707 	ld	l, #0x4b
   2E00 18 3E         [12]  708 	jr	00129$
                            709 ;src/lib/utilities.c:189: case Key_L:
   2E02                     710 00112$:
                            711 ;src/lib/utilities.c:190: return 'L';
   2E02 2E 4C         [ 7]  712 	ld	l, #0x4c
   2E04 18 3A         [12]  713 	jr	00129$
                            714 ;src/lib/utilities.c:191: case Key_M:
   2E06                     715 00113$:
                            716 ;src/lib/utilities.c:192: return 'M';
   2E06 2E 4D         [ 7]  717 	ld	l, #0x4d
   2E08 18 36         [12]  718 	jr	00129$
                            719 ;src/lib/utilities.c:193: case Key_N:
   2E0A                     720 00114$:
                            721 ;src/lib/utilities.c:194: return 'N';
   2E0A 2E 4E         [ 7]  722 	ld	l, #0x4e
   2E0C 18 32         [12]  723 	jr	00129$
                            724 ;src/lib/utilities.c:195: case Key_O:
   2E0E                     725 00115$:
                            726 ;src/lib/utilities.c:196: return 'O';
   2E0E 2E 4F         [ 7]  727 	ld	l, #0x4f
   2E10 18 2E         [12]  728 	jr	00129$
                            729 ;src/lib/utilities.c:197: case Key_P:
   2E12                     730 00116$:
                            731 ;src/lib/utilities.c:198: return 'P';
   2E12 2E 50         [ 7]  732 	ld	l, #0x50
   2E14 18 2A         [12]  733 	jr	00129$
                            734 ;src/lib/utilities.c:199: case Key_Q:
   2E16                     735 00117$:
                            736 ;src/lib/utilities.c:200: return 'Q';
   2E16 2E 51         [ 7]  737 	ld	l, #0x51
   2E18 18 26         [12]  738 	jr	00129$
                            739 ;src/lib/utilities.c:201: case Key_R:
   2E1A                     740 00118$:
                            741 ;src/lib/utilities.c:202: return 'R';
   2E1A 2E 52         [ 7]  742 	ld	l, #0x52
   2E1C 18 22         [12]  743 	jr	00129$
                            744 ;src/lib/utilities.c:203: case Key_S:
   2E1E                     745 00119$:
                            746 ;src/lib/utilities.c:204: return 'S';
   2E1E 2E 53         [ 7]  747 	ld	l, #0x53
   2E20 18 1E         [12]  748 	jr	00129$
                            749 ;src/lib/utilities.c:205: case Key_T:
   2E22                     750 00120$:
                            751 ;src/lib/utilities.c:206: return 'T';
   2E22 2E 54         [ 7]  752 	ld	l, #0x54
   2E24 18 1A         [12]  753 	jr	00129$
                            754 ;src/lib/utilities.c:207: case Key_U:
   2E26                     755 00121$:
                            756 ;src/lib/utilities.c:208: return 'U';
   2E26 2E 55         [ 7]  757 	ld	l, #0x55
   2E28 18 16         [12]  758 	jr	00129$
                            759 ;src/lib/utilities.c:209: case Key_V:
   2E2A                     760 00122$:
                            761 ;src/lib/utilities.c:210: return 'V';
   2E2A 2E 56         [ 7]  762 	ld	l, #0x56
   2E2C 18 12         [12]  763 	jr	00129$
                            764 ;src/lib/utilities.c:211: case Key_W:
   2E2E                     765 00123$:
                            766 ;src/lib/utilities.c:212: return 'W';
   2E2E 2E 57         [ 7]  767 	ld	l, #0x57
   2E30 18 0E         [12]  768 	jr	00129$
                            769 ;src/lib/utilities.c:213: case Key_X:
   2E32                     770 00124$:
                            771 ;src/lib/utilities.c:214: return 'X';
   2E32 2E 58         [ 7]  772 	ld	l, #0x58
   2E34 18 0A         [12]  773 	jr	00129$
                            774 ;src/lib/utilities.c:215: case Key_Y:
   2E36                     775 00125$:
                            776 ;src/lib/utilities.c:216: return 'Y';
   2E36 2E 59         [ 7]  777 	ld	l, #0x59
   2E38 18 06         [12]  778 	jr	00129$
                            779 ;src/lib/utilities.c:217: case Key_Z:
   2E3A                     780 00126$:
                            781 ;src/lib/utilities.c:218: return 'Z';
   2E3A 2E 5A         [ 7]  782 	ld	l, #0x5a
   2E3C 18 02         [12]  783 	jr	00129$
                            784 ;src/lib/utilities.c:219: default:
   2E3E                     785 00127$:
                            786 ;src/lib/utilities.c:220: return ' ';
   2E3E 2E 20         [ 7]  787 	ld	l, #0x20
                            788 ;src/lib/utilities.c:221: }
   2E40                     789 00129$:
   2E40 DD E1         [14]  790 	pop	ix
   2E42 C9            [10]  791 	ret
                            792 ;src/lib/utilities.c:225: inline void u_get_delta(const dir_t dir, i8 *dx, i8 *dy) {
                            793 ;	---------------------------------
                            794 ; Function u_get_delta
                            795 ; ---------------------------------
   2E43                     796 _u_get_delta::
   2E43 DD E5         [15]  797 	push	ix
   2E45 DD 21 00 00   [14]  798 	ld	ix,#0
   2E49 DD 39         [15]  799 	add	ix,sp
                            800 ;src/lib/utilities.c:229: *dx = (offsets[(int)dir][0]);
   2E4B DD 4E 05      [19]  801 	ld	c,5 (ix)
   2E4E DD 46 06      [19]  802 	ld	b,6 (ix)
   2E51 11 6F 2E      [10]  803 	ld	de, #_u_get_delta_offsets_1_307+0
   2E54 DD 6E 04      [19]  804 	ld	l, 4 (ix)
   2E57 DD 7E 04      [19]  805 	ld	a, 4 (ix)
   2E5A 17            [ 4]  806 	rla
   2E5B 9F            [ 4]  807 	sbc	a, a
   2E5C 67            [ 4]  808 	ld	h, a
   2E5D 29            [11]  809 	add	hl, hl
   2E5E 19            [11]  810 	add	hl,de
   2E5F EB            [ 4]  811 	ex	de,hl
   2E60 1A            [ 7]  812 	ld	a, (de)
   2E61 02            [ 7]  813 	ld	(bc), a
                            814 ;src/lib/utilities.c:230: *dy = (offsets[(int)dir][1]);
   2E62 DD 4E 07      [19]  815 	ld	c,7 (ix)
   2E65 DD 46 08      [19]  816 	ld	b,8 (ix)
   2E68 EB            [ 4]  817 	ex	de,hl
   2E69 23            [ 6]  818 	inc	hl
   2E6A 7E            [ 7]  819 	ld	a, (hl)
   2E6B 02            [ 7]  820 	ld	(bc), a
                            821 ;src/lib/utilities.c:232: return;
   2E6C DD E1         [14]  822 	pop	ix
   2E6E C9            [10]  823 	ret
   2E6F                     824 _u_get_delta_offsets_1_307:
   2E6F 00                  825 	.db #0x00	;  0
   2E70 FF                  826 	.db #0xff	; -1
   2E71 01                  827 	.db #0x01	;  1
   2E72 00                  828 	.db #0x00	;  0
   2E73 00                  829 	.db #0x00	;  0
   2E74 01                  830 	.db #0x01	;  1
   2E75 FF                  831 	.db #0xff	; -1
   2E76 00                  832 	.db #0x00	;  0
                            833 ;src/lib/utilities.c:236: inline bool u_bounds_delta_check(const i16 x, const i16 y, const i8 dx,
                            834 ;	---------------------------------
                            835 ; Function u_bounds_delta_check
                            836 ; ---------------------------------
   2E77                     837 _u_bounds_delta_check::
                            838 ;src/lib/utilities.c:239: if (x + dx >= GRID_U_W)
   2E77 FD 21 06 00   [14]  839 	ld	iy, #6
   2E7B FD 39         [15]  840 	add	iy, sp
   2E7D FD 4E 00      [19]  841 	ld	c, 0 (iy)
   2E80 FD 7E 00      [19]  842 	ld	a, 0 (iy)
   2E83 17            [ 4]  843 	rla
   2E84 9F            [ 4]  844 	sbc	a, a
   2E85 47            [ 4]  845 	ld	b, a
   2E86 21 02 00      [10]  846 	ld	hl, #2
   2E89 39            [11]  847 	add	hl, sp
   2E8A 7E            [ 7]  848 	ld	a, (hl)
   2E8B 23            [ 6]  849 	inc	hl
   2E8C 66            [ 7]  850 	ld	h, (hl)
   2E8D 6F            [ 4]  851 	ld	l, a
   2E8E 09            [11]  852 	add	hl, bc
   2E8F 7D            [ 4]  853 	ld	a, l
   2E90 D6 19         [ 7]  854 	sub	a, #0x19
   2E92 7C            [ 4]  855 	ld	a, h
   2E93 17            [ 4]  856 	rla
   2E94 3F            [ 4]  857 	ccf
   2E95 1F            [ 4]  858 	rra
   2E96 DE 80         [ 7]  859 	sbc	a, #0x80
   2E98 38 03         [12]  860 	jr	C,00102$
                            861 ;src/lib/utilities.c:240: return false;
   2E9A 2E 00         [ 7]  862 	ld	l, #0x00
   2E9C C9            [10]  863 	ret
   2E9D                     864 00102$:
                            865 ;src/lib/utilities.c:241: if (x + dx < 0)
   2E9D CB 7C         [ 8]  866 	bit	7, h
   2E9F 28 03         [12]  867 	jr	Z,00104$
                            868 ;src/lib/utilities.c:242: return false;
   2EA1 2E 00         [ 7]  869 	ld	l, #0x00
   2EA3 C9            [10]  870 	ret
   2EA4                     871 00104$:
                            872 ;src/lib/utilities.c:243: if (y + dy >= GRID_U_H)
   2EA4 FD 21 07 00   [14]  873 	ld	iy, #7
   2EA8 FD 39         [15]  874 	add	iy, sp
   2EAA FD 4E 00      [19]  875 	ld	c, 0 (iy)
   2EAD FD 7E 00      [19]  876 	ld	a, 0 (iy)
   2EB0 17            [ 4]  877 	rla
   2EB1 9F            [ 4]  878 	sbc	a, a
   2EB2 47            [ 4]  879 	ld	b, a
   2EB3 21 04 00      [10]  880 	ld	hl, #4
   2EB6 39            [11]  881 	add	hl, sp
   2EB7 7E            [ 7]  882 	ld	a, (hl)
   2EB8 23            [ 6]  883 	inc	hl
   2EB9 66            [ 7]  884 	ld	h, (hl)
   2EBA 6F            [ 4]  885 	ld	l, a
   2EBB 09            [11]  886 	add	hl, bc
   2EBC 7D            [ 4]  887 	ld	a, l
   2EBD D6 11         [ 7]  888 	sub	a, #0x11
   2EBF 7C            [ 4]  889 	ld	a, h
   2EC0 17            [ 4]  890 	rla
   2EC1 3F            [ 4]  891 	ccf
   2EC2 1F            [ 4]  892 	rra
   2EC3 DE 80         [ 7]  893 	sbc	a, #0x80
   2EC5 38 03         [12]  894 	jr	C,00106$
                            895 ;src/lib/utilities.c:244: return false;
   2EC7 2E 00         [ 7]  896 	ld	l, #0x00
   2EC9 C9            [10]  897 	ret
   2ECA                     898 00106$:
                            899 ;src/lib/utilities.c:245: if (y + dy < 0)
   2ECA CB 7C         [ 8]  900 	bit	7, h
   2ECC 28 03         [12]  901 	jr	Z,00108$
                            902 ;src/lib/utilities.c:246: return false;
   2ECE 2E 00         [ 7]  903 	ld	l, #0x00
   2ED0 C9            [10]  904 	ret
   2ED1                     905 00108$:
                            906 ;src/lib/utilities.c:248: return true;
   2ED1 2E 01         [ 7]  907 	ld	l, #0x01
   2ED3 C9            [10]  908 	ret
                            909 ;src/lib/utilities.c:252: inline bool u_bounds_check(const i16 x, const i16 y) {
                            910 ;	---------------------------------
                            911 ; Function u_bounds_check
                            912 ; ---------------------------------
   2ED4                     913 _u_bounds_check::
                            914 ;src/lib/utilities.c:254: if (x < 0)
   2ED4 21 03 00      [10]  915 	ld	hl, #2+1
   2ED7 39            [11]  916 	add	hl, sp
   2ED8 CB 7E         [12]  917 	bit	7, (hl)
   2EDA 28 03         [12]  918 	jr	Z,00102$
                            919 ;src/lib/utilities.c:255: return false;
   2EDC 2E 00         [ 7]  920 	ld	l, #0x00
   2EDE C9            [10]  921 	ret
   2EDF                     922 00102$:
                            923 ;src/lib/utilities.c:256: if (x >= GRID_U_W)
   2EDF FD 21 02 00   [14]  924 	ld	iy, #2
   2EE3 FD 39         [15]  925 	add	iy, sp
   2EE5 FD 7E 00      [19]  926 	ld	a, 0 (iy)
   2EE8 D6 19         [ 7]  927 	sub	a, #0x19
   2EEA FD 7E 01      [19]  928 	ld	a, 1 (iy)
   2EED 17            [ 4]  929 	rla
   2EEE 3F            [ 4]  930 	ccf
   2EEF 1F            [ 4]  931 	rra
   2EF0 DE 80         [ 7]  932 	sbc	a, #0x80
   2EF2 38 03         [12]  933 	jr	C,00104$
                            934 ;src/lib/utilities.c:257: return false;
   2EF4 2E 00         [ 7]  935 	ld	l, #0x00
   2EF6 C9            [10]  936 	ret
   2EF7                     937 00104$:
                            938 ;src/lib/utilities.c:258: if (y >= GRID_U_H)
   2EF7 FD 21 04 00   [14]  939 	ld	iy, #4
   2EFB FD 39         [15]  940 	add	iy, sp
   2EFD FD 7E 00      [19]  941 	ld	a, 0 (iy)
   2F00 D6 11         [ 7]  942 	sub	a, #0x11
   2F02 FD 7E 01      [19]  943 	ld	a, 1 (iy)
   2F05 17            [ 4]  944 	rla
   2F06 3F            [ 4]  945 	ccf
   2F07 1F            [ 4]  946 	rra
   2F08 DE 80         [ 7]  947 	sbc	a, #0x80
   2F0A 38 03         [12]  948 	jr	C,00106$
                            949 ;src/lib/utilities.c:259: return false;
   2F0C 2E 00         [ 7]  950 	ld	l, #0x00
   2F0E C9            [10]  951 	ret
   2F0F                     952 00106$:
                            953 ;src/lib/utilities.c:260: if (y < 0)
   2F0F 21 05 00      [10]  954 	ld	hl, #4+1
   2F12 39            [11]  955 	add	hl, sp
   2F13 CB 7E         [12]  956 	bit	7, (hl)
   2F15 28 03         [12]  957 	jr	Z,00108$
                            958 ;src/lib/utilities.c:261: return false;
   2F17 2E 00         [ 7]  959 	ld	l, #0x00
   2F19 C9            [10]  960 	ret
   2F1A                     961 00108$:
                            962 ;src/lib/utilities.c:263: return true;
   2F1A 2E 01         [ 7]  963 	ld	l, #0x01
   2F1C C9            [10]  964 	ret
                            965 ;src/lib/utilities.c:267: void u_clear_input(void) {
                            966 ;	---------------------------------
                            967 ; Function u_clear_input
                            968 ; ---------------------------------
   2F1D                     969 _u_clear_input::
                            970 ;src/lib/utilities.c:269: cpct_memset(cpct_keyboardStatusBuffer, 0xff,
   2F1D 21 0A 00      [10]  971 	ld	hl, #0x000a
   2F20 E5            [11]  972 	push	hl
   2F21 3E FF         [ 7]  973 	ld	a, #0xff
   2F23 F5            [11]  974 	push	af
   2F24 33            [ 6]  975 	inc	sp
   2F25 21 53 8E      [10]  976 	ld	hl, #_cpct_keyboardStatusBuffer
   2F28 E5            [11]  977 	push	hl
   2F29 CD 2E 91      [17]  978 	call	_cpct_memset
   2F2C C9            [10]  979 	ret
                            980 ;src/lib/utilities.c:274: void u_clock_interrupt(void) {
                            981 ;	---------------------------------
                            982 ; Function u_clock_interrupt
                            983 ; ---------------------------------
   2F2D                     984 _u_clock_interrupt::
                            985 ;src/lib/utilities.c:279: if (g_clock_on) {
   2F2D 21 84 A0      [10]  986 	ld	hl,#_g_clock_on+0
   2F30 CB 46         [12]  987 	bit	0, (hl)
   2F32 C8            [11]  988 	ret	Z
                            989 ;src/lib/utilities.c:286: count = ++count % 6;
   2F33 21 85 A0      [10]  990 	ld	hl, #_u_clock_interrupt_count_1_315+0
   2F36 34            [11]  991 	inc	(hl)
   2F37 3E 06         [ 7]  992 	ld	a, #0x06
   2F39 F5            [11]  993 	push	af
   2F3A 33            [ 6]  994 	inc	sp
   2F3B 3A 85 A0      [13]  995 	ld	a, (_u_clock_interrupt_count_1_315)
   2F3E F5            [11]  996 	push	af
   2F3F 33            [ 6]  997 	inc	sp
   2F40 CD 3C 8E      [17]  998 	call	__moduchar
   2F43 F1            [10]  999 	pop	af
   2F44 FD 21 85 A0   [14] 1000 	ld	iy, #_u_clock_interrupt_count_1_315
   2F48 FD 75 00      [19] 1001 	ld	0 (iy), l
                           1002 ;src/lib/utilities.c:287: if (count == 5) {
   2F4B FD 7E 00      [19] 1003 	ld	a, 0 (iy)
   2F4E D6 05         [ 7] 1004 	sub	a, #0x05
   2F50 C0            [11] 1005 	ret	NZ
                           1006 ;src/lib/utilities.c:288: g_clock.ms += 20;
   2F51 ED 4B 93 A2   [20] 1007 	ld	bc, (#_g_clock + 0)
   2F55 21 14 00      [10] 1008 	ld	hl, #0x0014
   2F58 09            [11] 1009 	add	hl,bc
   2F59 4D            [ 4] 1010 	ld	c, l
   2F5A 44            [ 4] 1011 	ld	b, h
   2F5B ED 43 93 A2   [20] 1012 	ld	(_g_clock), bc
                           1013 ;src/lib/utilities.c:289: if (g_clock.ms == 1000) {
   2F5F 79            [ 4] 1014 	ld	a, c
   2F60 D6 E8         [ 7] 1015 	sub	a, #0xe8
   2F62 C0            [11] 1016 	ret	NZ
   2F63 78            [ 4] 1017 	ld	a, b
   2F64 D6 03         [ 7] 1018 	sub	a, #0x03
   2F66 C0            [11] 1019 	ret	NZ
                           1020 ;src/lib/utilities.c:290: ++g_clock.s;
   2F67 ED 4B 95 A2   [20] 1021 	ld	bc, (#(_g_clock + 0x0002) + 0)
   2F6B 03            [ 6] 1022 	inc	bc
   2F6C ED 43 95 A2   [20] 1023 	ld	((_g_clock + 0x0002)), bc
                           1024 ;src/lib/utilities.c:291: g_clock.ms = 0;
   2F70 21 00 00      [10] 1025 	ld	hl, #0x0000
   2F73 22 93 A2      [16] 1026 	ld	(_g_clock), hl
   2F76 C9            [10] 1027 	ret
                           1028 ;src/lib/utilities.c:304: void u_reset_clock(void) {
                           1029 ;	---------------------------------
                           1030 ; Function u_reset_clock
                           1031 ; ---------------------------------
   2F77                    1032 _u_reset_clock::
                           1033 ;src/lib/utilities.c:306: g_clock.ms = g_clock.s = 0;
   2F77 21 00 00      [10] 1034 	ld	hl, #0x0000
   2F7A 22 95 A2      [16] 1035 	ld	((_g_clock + 0x0002)), hl
   2F7D 2E 00         [ 7] 1036 	ld	l, #0x00
   2F7F 22 93 A2      [16] 1037 	ld	(_g_clock), hl
   2F82 C9            [10] 1038 	ret
                           1039 ;src/lib/utilities.c:310: inline bool u_check_collide(const i8 x1, const i8 y1, const i8 x2,
                           1040 ;	---------------------------------
                           1041 ; Function u_check_collide
                           1042 ; ---------------------------------
   2F83                    1043 _u_check_collide::
                           1044 ;src/lib/utilities.c:313: return ((x1 == x2) && (y1 == y2));
   2F83 21 02 00      [10] 1045 	ld	hl, #2+0
   2F86 39            [11] 1046 	add	hl, sp
   2F87 7E            [ 7] 1047 	ld	a, (hl)
   2F88 FD 21 04 00   [14] 1048 	ld	iy, #4
   2F8C FD 39         [15] 1049 	add	iy, sp
   2F8E FD 96 00      [19] 1050 	sub	a, 0 (iy)
   2F91 20 10         [12] 1051 	jr	NZ,00103$
   2F93 21 03 00      [10] 1052 	ld	hl, #3+0
   2F96 39            [11] 1053 	add	hl, sp
   2F97 7E            [ 7] 1054 	ld	a, (hl)
   2F98 FD 21 05 00   [14] 1055 	ld	iy, #5
   2F9C FD 39         [15] 1056 	add	iy, sp
   2F9E FD 96 00      [19] 1057 	sub	a, 0 (iy)
   2FA1 28 03         [12] 1058 	jr	Z,00104$
   2FA3                    1059 00103$:
   2FA3 2E 00         [ 7] 1060 	ld	l, #0x00
   2FA5 C9            [10] 1061 	ret
   2FA6                    1062 00104$:
   2FA6 2E 01         [ 7] 1063 	ld	l, #0x01
   2FA8 C9            [10] 1064 	ret
                           1065 ;src/lib/utilities.c:317: void u_sort_hiscores(void) {
                           1066 ;	---------------------------------
                           1067 ; Function u_sort_hiscores
                           1068 ; ---------------------------------
   2FA9                    1069 _u_sort_hiscores::
                           1070 ;src/lib/utilities.c:324: u_quicksort(g_hiscores, n);
   2FA9 3E 0A         [ 7] 1071 	ld	a, #0x0a
   2FAB F5            [11] 1072 	push	af
   2FAC 33            [ 6] 1073 	inc	sp
   2FAD 21 FA 9F      [10] 1074 	ld	hl, #_g_hiscores
   2FB0 E5            [11] 1075 	push	hl
   2FB1 CD B7 2F      [17] 1076 	call	_u_quicksort
   2FB4 F1            [10] 1077 	pop	af
   2FB5 33            [ 6] 1078 	inc	sp
   2FB6 C9            [10] 1079 	ret
                           1080 ;src/lib/utilities.c:329: static void u_quicksort(score_t *arr, u8 len) {
                           1081 ;	---------------------------------
                           1082 ; Function u_quicksort
                           1083 ; ---------------------------------
   2FB7                    1084 _u_quicksort:
   2FB7 DD E5         [15] 1085 	push	ix
   2FB9 DD 21 00 00   [14] 1086 	ld	ix,#0
   2FBD DD 39         [15] 1087 	add	ix,sp
   2FBF 21 DA FF      [10] 1088 	ld	hl, #-38
   2FC2 39            [11] 1089 	add	hl, sp
   2FC3 F9            [ 6] 1090 	ld	sp, hl
                           1091 ;src/lib/utilities.c:335: if (len < 2)
   2FC4 DD 7E 06      [19] 1092 	ld	a, 6 (ix)
   2FC7 D6 02         [ 7] 1093 	sub	a, #0x02
                           1094 ;src/lib/utilities.c:336: return;
   2FC9 DA 02 32      [10] 1095 	jp	C,00114$
                           1096 ;src/lib/utilities.c:338: pivot = arr[len / 2].score;
   2FCC DD 4E 06      [19] 1097 	ld	c, 6 (ix)
   2FCF CB 39         [ 8] 1098 	srl	c
   2FD1 06 00         [ 7] 1099 	ld	b,#0x00
   2FD3 69            [ 4] 1100 	ld	l, c
   2FD4 60            [ 4] 1101 	ld	h, b
   2FD5 29            [11] 1102 	add	hl, hl
   2FD6 29            [11] 1103 	add	hl, hl
   2FD7 29            [11] 1104 	add	hl, hl
   2FD8 09            [11] 1105 	add	hl, bc
   2FD9 4D            [ 4] 1106 	ld	c, l
   2FDA 44            [ 4] 1107 	ld	b, h
   2FDB DD 6E 04      [19] 1108 	ld	l,4 (ix)
   2FDE DD 66 05      [19] 1109 	ld	h,5 (ix)
   2FE1 09            [11] 1110 	add	hl, bc
   2FE2 11 04 00      [10] 1111 	ld	de, #0x0004
   2FE5 19            [11] 1112 	add	hl, de
   2FE6 7E            [ 7] 1113 	ld	a, (hl)
   2FE7 DD 77 E4      [19] 1114 	ld	-28 (ix), a
   2FEA 23            [ 6] 1115 	inc	hl
   2FEB 7E            [ 7] 1116 	ld	a, (hl)
   2FEC DD 77 E5      [19] 1117 	ld	-27 (ix), a
   2FEF 23            [ 6] 1118 	inc	hl
   2FF0 7E            [ 7] 1119 	ld	a, (hl)
   2FF1 DD 77 E6      [19] 1120 	ld	-26 (ix), a
   2FF4 23            [ 6] 1121 	inc	hl
   2FF5 7E            [ 7] 1122 	ld	a, (hl)
   2FF6 DD 77 E7      [19] 1123 	ld	-25 (ix), a
                           1124 ;src/lib/utilities.c:340: for (i = 0, j = len - 1;; i++, j--) {
   2FF9 DD 36 E3 00   [19] 1125 	ld	-29 (ix), #0x00
   2FFD DD 7E 06      [19] 1126 	ld	a, 6 (ix)
   3000 C6 FF         [ 7] 1127 	add	a, #0xff
   3002 DD 77 FC      [19] 1128 	ld	-4 (ix), a
                           1129 ;src/lib/utilities.c:342: while (arr[i].score < pivot)
   3005 21 00 00      [10] 1130 	ld	hl, #0x0000
   3008 39            [11] 1131 	add	hl, sp
   3009 DD 75 FD      [19] 1132 	ld	-3 (ix), l
   300C DD 74 FE      [19] 1133 	ld	-2 (ix), h
   300F DD 7E FD      [19] 1134 	ld	a, -3 (ix)
   3012 DD 77 F0      [19] 1135 	ld	-16 (ix), a
   3015 DD 7E FE      [19] 1136 	ld	a, -2 (ix)
   3018 DD 77 F1      [19] 1137 	ld	-15 (ix), a
   301B DD 7E FD      [19] 1138 	ld	a, -3 (ix)
   301E DD 77 F2      [19] 1139 	ld	-14 (ix), a
   3021 DD 7E FE      [19] 1140 	ld	a, -2 (ix)
   3024 DD 77 F3      [19] 1141 	ld	-13 (ix), a
   3027                    1142 00103$:
   3027 DD 4E E3      [19] 1143 	ld	c,-29 (ix)
   302A 06 00         [ 7] 1144 	ld	b,#0x00
   302C 69            [ 4] 1145 	ld	l, c
   302D 60            [ 4] 1146 	ld	h, b
   302E 29            [11] 1147 	add	hl, hl
   302F 29            [11] 1148 	add	hl, hl
   3030 29            [11] 1149 	add	hl, hl
   3031 09            [11] 1150 	add	hl, bc
   3032 4D            [ 4] 1151 	ld	c, l
   3033 44            [ 4] 1152 	ld	b, h
   3034 DD 7E 04      [19] 1153 	ld	a, 4 (ix)
   3037 81            [ 4] 1154 	add	a, c
   3038 DD 77 F4      [19] 1155 	ld	-12 (ix), a
   303B DD 7E 05      [19] 1156 	ld	a, 5 (ix)
   303E 88            [ 4] 1157 	adc	a, b
   303F DD 77 F5      [19] 1158 	ld	-11 (ix), a
   3042 DD 7E F4      [19] 1159 	ld	a, -12 (ix)
   3045 C6 04         [ 7] 1160 	add	a, #0x04
   3047 DD 77 F8      [19] 1161 	ld	-8 (ix), a
   304A DD 7E F5      [19] 1162 	ld	a, -11 (ix)
   304D CE 00         [ 7] 1163 	adc	a, #0x00
   304F DD 77 F9      [19] 1164 	ld	-7 (ix), a
   3052 DD 6E F8      [19] 1165 	ld	l,-8 (ix)
   3055 DD 66 F9      [19] 1166 	ld	h,-7 (ix)
   3058 4E            [ 7] 1167 	ld	c, (hl)
   3059 23            [ 6] 1168 	inc	hl
   305A 46            [ 7] 1169 	ld	b, (hl)
   305B 23            [ 6] 1170 	inc	hl
   305C 5E            [ 7] 1171 	ld	e, (hl)
   305D 23            [ 6] 1172 	inc	hl
   305E 56            [ 7] 1173 	ld	d, (hl)
                           1174 ;src/lib/utilities.c:343: i++;
   305F DD 7E E3      [19] 1175 	ld	a, -29 (ix)
   3062 3C            [ 4] 1176 	inc	a
   3063 DD 77 F7      [19] 1177 	ld	-9 (ix), a
                           1178 ;src/lib/utilities.c:342: while (arr[i].score < pivot)
   3066 79            [ 4] 1179 	ld	a, c
   3067 DD 96 E4      [19] 1180 	sub	a, -28 (ix)
   306A 78            [ 4] 1181 	ld	a, b
   306B DD 9E E5      [19] 1182 	sbc	a, -27 (ix)
   306E 7B            [ 4] 1183 	ld	a, e
   306F DD 9E E6      [19] 1184 	sbc	a, -26 (ix)
   3072 7A            [ 4] 1185 	ld	a, d
   3073 DD 9E E7      [19] 1186 	sbc	a, -25 (ix)
   3076 30 08         [12] 1187 	jr	NC,00120$
                           1188 ;src/lib/utilities.c:343: i++;
   3078 DD 7E F7      [19] 1189 	ld	a, -9 (ix)
   307B DD 77 E3      [19] 1190 	ld	-29 (ix), a
   307E 18 A7         [12] 1191 	jr	00103$
                           1192 ;src/lib/utilities.c:344: while (arr[j].score > pivot)
   3080                    1193 00120$:
   3080 DD 7E FC      [19] 1194 	ld	a, -4 (ix)
   3083 DD 77 F6      [19] 1195 	ld	-10 (ix), a
   3086                    1196 00106$:
   3086 DD 4E F6      [19] 1197 	ld	c,-10 (ix)
   3089 06 00         [ 7] 1198 	ld	b,#0x00
   308B 69            [ 4] 1199 	ld	l, c
   308C 60            [ 4] 1200 	ld	h, b
   308D 29            [11] 1201 	add	hl, hl
   308E 29            [11] 1202 	add	hl, hl
   308F 29            [11] 1203 	add	hl, hl
   3090 09            [11] 1204 	add	hl, bc
   3091 4D            [ 4] 1205 	ld	c, l
   3092 44            [ 4] 1206 	ld	b, h
   3093 DD 7E 04      [19] 1207 	ld	a, 4 (ix)
   3096 81            [ 4] 1208 	add	a, c
   3097 DD 77 FA      [19] 1209 	ld	-6 (ix), a
   309A DD 7E 05      [19] 1210 	ld	a, 5 (ix)
   309D 88            [ 4] 1211 	adc	a, b
   309E DD 77 FB      [19] 1212 	ld	-5 (ix), a
   30A1 DD 7E FA      [19] 1213 	ld	a, -6 (ix)
   30A4 C6 04         [ 7] 1214 	add	a, #0x04
   30A6 DD 77 E8      [19] 1215 	ld	-24 (ix), a
   30A9 DD 7E FB      [19] 1216 	ld	a, -5 (ix)
   30AC CE 00         [ 7] 1217 	adc	a, #0x00
   30AE DD 77 E9      [19] 1218 	ld	-23 (ix), a
   30B1 DD 5E E8      [19] 1219 	ld	e,-24 (ix)
   30B4 DD 56 E9      [19] 1220 	ld	d,-23 (ix)
   30B7 21 10 00      [10] 1221 	ld	hl, #0x0010
   30BA 39            [11] 1222 	add	hl, sp
   30BB EB            [ 4] 1223 	ex	de, hl
   30BC 01 04 00      [10] 1224 	ld	bc, #0x0004
   30BF ED B0         [21] 1225 	ldir
                           1226 ;src/lib/utilities.c:345: j--;
   30C1 DD 7E F6      [19] 1227 	ld	a, -10 (ix)
   30C4 C6 FF         [ 7] 1228 	add	a, #0xff
   30C6 DD 77 FF      [19] 1229 	ld	-1 (ix), a
                           1230 ;src/lib/utilities.c:344: while (arr[j].score > pivot)
   30C9 DD 7E E4      [19] 1231 	ld	a, -28 (ix)
   30CC DD 96 EA      [19] 1232 	sub	a, -22 (ix)
   30CF DD 7E E5      [19] 1233 	ld	a, -27 (ix)
   30D2 DD 9E EB      [19] 1234 	sbc	a, -21 (ix)
   30D5 DD 7E E6      [19] 1235 	ld	a, -26 (ix)
   30D8 DD 9E EC      [19] 1236 	sbc	a, -20 (ix)
   30DB DD 7E E7      [19] 1237 	ld	a, -25 (ix)
   30DE DD 9E ED      [19] 1238 	sbc	a, -19 (ix)
   30E1 30 08         [12] 1239 	jr	NC,00108$
                           1240 ;src/lib/utilities.c:345: j--;
   30E3 DD 7E FF      [19] 1241 	ld	a, -1 (ix)
   30E6 DD 77 F6      [19] 1242 	ld	-10 (ix), a
   30E9 18 9B         [12] 1243 	jr	00106$
   30EB                    1244 00108$:
                           1245 ;src/lib/utilities.c:347: if (i >= j)
   30EB DD 7E E3      [19] 1246 	ld	a, -29 (ix)
   30EE DD 96 F6      [19] 1247 	sub	a, -10 (ix)
   30F1 D2 DC 31      [10] 1248 	jp	NC, 00111$
                           1249 ;src/lib/utilities.c:350: temp.score = arr[i].score;
   30F4 DD 7E FD      [19] 1250 	ld	a, -3 (ix)
   30F7 C6 04         [ 7] 1251 	add	a, #0x04
   30F9 DD 77 EA      [19] 1252 	ld	-22 (ix), a
   30FC DD 7E FE      [19] 1253 	ld	a, -2 (ix)
   30FF CE 00         [ 7] 1254 	adc	a, #0x00
   3101 DD 77 EB      [19] 1255 	ld	-21 (ix), a
   3104 DD 6E F8      [19] 1256 	ld	l,-8 (ix)
   3107 DD 66 F9      [19] 1257 	ld	h,-7 (ix)
   310A 4E            [ 7] 1258 	ld	c, (hl)
   310B 23            [ 6] 1259 	inc	hl
   310C 46            [ 7] 1260 	ld	b, (hl)
   310D 23            [ 6] 1261 	inc	hl
   310E 5E            [ 7] 1262 	ld	e, (hl)
   310F 23            [ 6] 1263 	inc	hl
   3110 56            [ 7] 1264 	ld	d, (hl)
   3111 DD 6E EA      [19] 1265 	ld	l,-22 (ix)
   3114 DD 66 EB      [19] 1266 	ld	h,-21 (ix)
   3117 71            [ 7] 1267 	ld	(hl), c
   3118 23            [ 6] 1268 	inc	hl
   3119 70            [ 7] 1269 	ld	(hl), b
   311A 23            [ 6] 1270 	inc	hl
   311B 73            [ 7] 1271 	ld	(hl), e
   311C 23            [ 6] 1272 	inc	hl
   311D 72            [ 7] 1273 	ld	(hl), d
                           1274 ;src/lib/utilities.c:351: temp.width = arr[i].width;
   311E DD 7E FD      [19] 1275 	ld	a, -3 (ix)
   3121 C6 08         [ 7] 1276 	add	a, #0x08
   3123 DD 77 EE      [19] 1277 	ld	-18 (ix), a
   3126 DD 7E FE      [19] 1278 	ld	a, -2 (ix)
   3129 CE 00         [ 7] 1279 	adc	a, #0x00
   312B DD 77 EF      [19] 1280 	ld	-17 (ix), a
   312E FD 21 08 00   [14] 1281 	ld	iy, #0x0008
   3132 DD 5E F4      [19] 1282 	ld	e,-12 (ix)
   3135 DD 56 F5      [19] 1283 	ld	d,-11 (ix)
   3138 FD 19         [15] 1284 	add	iy, de
   313A FD 4E 00      [19] 1285 	ld	c, 0 (iy)
   313D DD 6E EE      [19] 1286 	ld	l,-18 (ix)
   3140 DD 66 EF      [19] 1287 	ld	h,-17 (ix)
   3143 71            [ 7] 1288 	ld	(hl), c
                           1289 ;src/lib/utilities.c:352: strcpy(temp.initials, arr[i].initials);
   3144 DD 5E F0      [19] 1290 	ld	e,-16 (ix)
   3147 DD 56 F1      [19] 1291 	ld	d,-15 (ix)
   314A DD 6E F4      [19] 1292 	ld	l,-12 (ix)
   314D DD 66 F5      [19] 1293 	ld	h,-11 (ix)
   3150 AF            [ 4] 1294 	xor	a, a
   3151                    1295 00141$:
   3151 BE            [ 7] 1296 	cp	a, (hl)
   3152 ED A0         [16] 1297 	ldi
   3154 20 FB         [12] 1298 	jr	NZ, 00141$
                           1299 ;src/lib/utilities.c:353: arr[i].score = arr[j].score;
   3156 DD 6E E8      [19] 1300 	ld	l,-24 (ix)
   3159 DD 66 E9      [19] 1301 	ld	h,-23 (ix)
   315C 4E            [ 7] 1302 	ld	c, (hl)
   315D 23            [ 6] 1303 	inc	hl
   315E 46            [ 7] 1304 	ld	b, (hl)
   315F 23            [ 6] 1305 	inc	hl
   3160 5E            [ 7] 1306 	ld	e, (hl)
   3161 23            [ 6] 1307 	inc	hl
   3162 56            [ 7] 1308 	ld	d, (hl)
   3163 DD 6E F8      [19] 1309 	ld	l,-8 (ix)
   3166 DD 66 F9      [19] 1310 	ld	h,-7 (ix)
   3169 71            [ 7] 1311 	ld	(hl), c
   316A 23            [ 6] 1312 	inc	hl
   316B 70            [ 7] 1313 	ld	(hl), b
   316C 23            [ 6] 1314 	inc	hl
   316D 73            [ 7] 1315 	ld	(hl), e
   316E 23            [ 6] 1316 	inc	hl
   316F 72            [ 7] 1317 	ld	(hl), d
                           1318 ;src/lib/utilities.c:354: arr[i].width = arr[j].width;
   3170 DD 7E FA      [19] 1319 	ld	a, -6 (ix)
   3173 C6 08         [ 7] 1320 	add	a, #0x08
   3175 4F            [ 4] 1321 	ld	c, a
   3176 DD 7E FB      [19] 1322 	ld	a, -5 (ix)
   3179 CE 00         [ 7] 1323 	adc	a, #0x00
   317B 47            [ 4] 1324 	ld	b, a
   317C 0A            [ 7] 1325 	ld	a, (bc)
   317D FD 77 00      [19] 1326 	ld	0 (iy), a
                           1327 ;src/lib/utilities.c:355: strcpy(arr[i].initials, arr[j].initials);
   3180 DD 5E F4      [19] 1328 	ld	e,-12 (ix)
   3183 DD 56 F5      [19] 1329 	ld	d,-11 (ix)
   3186 DD 6E FA      [19] 1330 	ld	l,-6 (ix)
   3189 DD 66 FB      [19] 1331 	ld	h,-5 (ix)
   318C C5            [11] 1332 	push	bc
   318D AF            [ 4] 1333 	xor	a, a
   318E                    1334 00142$:
   318E BE            [ 7] 1335 	cp	a, (hl)
   318F ED A0         [16] 1336 	ldi
   3191 20 FB         [12] 1337 	jr	NZ, 00142$
   3193 DD 5E EA      [19] 1338 	ld	e,-22 (ix)
   3196 DD 56 EB      [19] 1339 	ld	d,-21 (ix)
   3199 21 12 00      [10] 1340 	ld	hl, #0x0012
   319C 39            [11] 1341 	add	hl, sp
   319D EB            [ 4] 1342 	ex	de, hl
   319E 01 04 00      [10] 1343 	ld	bc, #0x0004
   31A1 ED B0         [21] 1344 	ldir
   31A3 DD 5E E8      [19] 1345 	ld	e,-24 (ix)
   31A6 DD 56 E9      [19] 1346 	ld	d,-23 (ix)
   31A9 21 12 00      [10] 1347 	ld	hl, #0x0012
   31AC 39            [11] 1348 	add	hl, sp
   31AD 01 04 00      [10] 1349 	ld	bc, #0x0004
   31B0 ED B0         [21] 1350 	ldir
   31B2 C1            [10] 1351 	pop	bc
                           1352 ;src/lib/utilities.c:357: arr[j].width = temp.width;
   31B3 DD 6E EE      [19] 1353 	ld	l,-18 (ix)
   31B6 DD 66 EF      [19] 1354 	ld	h,-17 (ix)
   31B9 7E            [ 7] 1355 	ld	a, (hl)
   31BA 02            [ 7] 1356 	ld	(bc), a
                           1357 ;src/lib/utilities.c:358: strcpy(arr[j].initials, temp.initials);
   31BB DD 5E FA      [19] 1358 	ld	e,-6 (ix)
   31BE DD 56 FB      [19] 1359 	ld	d,-5 (ix)
   31C1 DD 6E F2      [19] 1360 	ld	l,-14 (ix)
   31C4 DD 66 F3      [19] 1361 	ld	h,-13 (ix)
   31C7 AF            [ 4] 1362 	xor	a, a
   31C8                    1363 00143$:
   31C8 BE            [ 7] 1364 	cp	a, (hl)
   31C9 ED A0         [16] 1365 	ldi
   31CB 20 FB         [12] 1366 	jr	NZ, 00143$
                           1367 ;src/lib/utilities.c:340: for (i = 0, j = len - 1;; i++, j--) {
   31CD DD 7E F7      [19] 1368 	ld	a, -9 (ix)
   31D0 DD 77 E3      [19] 1369 	ld	-29 (ix), a
   31D3 DD 7E FF      [19] 1370 	ld	a, -1 (ix)
   31D6 DD 77 FC      [19] 1371 	ld	-4 (ix), a
   31D9 C3 27 30      [10] 1372 	jp	00103$
   31DC                    1373 00111$:
                           1374 ;src/lib/utilities.c:361: u_quicksort(arr, i);
   31DC DD 7E E3      [19] 1375 	ld	a, -29 (ix)
   31DF F5            [11] 1376 	push	af
   31E0 33            [ 6] 1377 	inc	sp
   31E1 DD 6E 04      [19] 1378 	ld	l,4 (ix)
   31E4 DD 66 05      [19] 1379 	ld	h,5 (ix)
   31E7 E5            [11] 1380 	push	hl
   31E8 CD B7 2F      [17] 1381 	call	_u_quicksort
   31EB F1            [10] 1382 	pop	af
   31EC 33            [ 6] 1383 	inc	sp
                           1384 ;src/lib/utilities.c:362: u_quicksort(arr + i, len - i);
   31ED DD 7E 06      [19] 1385 	ld	a, 6 (ix)
   31F0 DD 96 E3      [19] 1386 	sub	a, -29 (ix)
   31F3 47            [ 4] 1387 	ld	b, a
   31F4 C5            [11] 1388 	push	bc
   31F5 33            [ 6] 1389 	inc	sp
   31F6 DD 6E F4      [19] 1390 	ld	l,-12 (ix)
   31F9 DD 66 F5      [19] 1391 	ld	h,-11 (ix)
   31FC E5            [11] 1392 	push	hl
   31FD CD B7 2F      [17] 1393 	call	_u_quicksort
   3200 F1            [10] 1394 	pop	af
   3201 33            [ 6] 1395 	inc	sp
   3202                    1396 00114$:
   3202 DD F9         [10] 1397 	ld	sp, ix
   3204 DD E1         [14] 1398 	pop	ix
   3206 C9            [10] 1399 	ret
                           1400 ;src/lib/utilities.c:366: static void u_sort_swap(score_t *h1, score_t *h2) {
                           1401 ;	---------------------------------
                           1402 ; Function u_sort_swap
                           1403 ; ---------------------------------
   3207                    1404 _u_sort_swap:
                           1405 ;src/lib/utilities.c:370: h2 = temp;
   3207 C9            [10] 1406 	ret
                           1407 ;src/lib/utilities.c:374: static int u_qsort_compare(const void *h1, const void *h2) {
                           1408 ;	---------------------------------
                           1409 ; Function u_qsort_compare
                           1410 ; ---------------------------------
   3208                    1411 _u_qsort_compare:
                           1412 ;src/lib/utilities.c:391: return 0;
   3208 21 00 00      [10] 1413 	ld	hl, #0x0000
   320B C9            [10] 1414 	ret
                           1415 	.area _CODE
                           1416 	.area _INITIALIZER
   A328                    1417 __xinit__g_clock:
   A328 00 00              1418 	.dw #0x0000
   A32A 00 00              1419 	.dw #0x0000
                           1420 	.area _CABS (ABS)
