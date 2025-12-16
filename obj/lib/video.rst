                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module video
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _u_bounds_check
                             12 	.globl _u_get_xy
                             13 	.globl _u_wait
                             14 	.globl _PlaySound
                             15 	.globl _strlen
                             16 	.globl _sprintf
                             17 	.globl _cpct_zx7b_decrunch_s
                             18 	.globl _cpct_getScreenPtr
                             19 	.globl _cpct_setPALColour
                             20 	.globl _cpct_setPalette
                             21 	.globl _cpct_waitVSYNCStart
                             22 	.globl _cpct_waitVSYNC
                             23 	.globl _cpct_setVideoMode
                             24 	.globl _cpct_drawSpriteMasked
                             25 	.globl _cpct_drawSprite
                             26 	.globl _cpct_drawSolidBox
                             27 	.globl _cpct_drawToSpriteBufferMasked
                             28 	.globl _cpct_drawToSpriteBuffer
                             29 	.globl _cpct_scanKeyboard_if
                             30 	.globl _cpct_memset_f64
                             31 	.globl _cpct_memset
                             32 	.globl _cpct_removeInterruptHandler
                             33 	.globl _cpct_disableFirmware
                             34 	.globl _v_edge_scrub_idx
                             35 	.globl _v_cycle_c
                             36 	.globl _v_frame_c
                             37 	.globl _v_pal_idx
                             38 	.globl _v_int_idx
                             39 	.globl _v_player_buf
                             40 	.globl _v_cells
                             41 	.globl _v_draw_logo
                             42 	.globl _v_init
                             43 	.globl _v_blk_scr
                             44 	.globl _v_wipe_scr
                             45 	.globl _v_clr_scr
                             46 	.globl _v_print_c
                             47 	.globl _v_print_n
                             48 	.globl _v_print
                             49 	.globl _v_reset_pal
                             50 	.globl _v_reset_pal_v
                             51 	.globl _v_wait_VSYNC
                             52 	.globl _v_get_pos
                             53 	.globl _v_flash_brd
                             54 	.globl _v_reset_timers
                             55 	.globl _v_interrupt
                             56 	.globl _v_draw_launch
                             57 	.globl _v_draw_player
                             58 	.globl _v_draw_enemies
                             59 	.globl _v_draw_bolts
                             60 	.globl _v_draw_box
                             61 	.globl _v_init_sprites
                             62 	.globl _v_get_sprite_p
                             63 	.globl _v_draw_player_bb
                             64 	.globl _v_draw_grid
                             65 	.globl _v_scrub_grid_edges_slice
                             66 ;--------------------------------------------------------
                             67 ; special function registers
                             68 ;--------------------------------------------------------
                             69 ;--------------------------------------------------------
                             70 ; ram data
                             71 ;--------------------------------------------------------
                             72 	.area _DATA
   A086                      73 _v_player_buf::
   A086                      74 	.ds 270
   A194                      75 _v_cell_buf_0:
   A194                      76 	.ds 30
   A1B2                      77 _v_cell_buf_1:
   A1B2                      78 	.ds 30
   A1D0                      79 _v_cell_buf_2:
   A1D0                      80 	.ds 30
   A1EE                      81 _v_cell_buf_3:
   A1EE                      82 	.ds 30
   A20C                      83 _v_cell_buf_4:
   A20C                      84 	.ds 30
   A22A                      85 _v_cell_buf_5:
   A22A                      86 	.ds 30
   A248                      87 _v_cell_buf_6:
   A248                      88 	.ds 30
   A266                      89 _v_cell_buf_7:
   A266                      90 	.ds 30
                             91 ;--------------------------------------------------------
                             92 ; ram data
                             93 ;--------------------------------------------------------
                             94 	.area _INITIALIZED
   A297                      95 _v_int_idx::
   A297                      96 	.ds 1
   A298                      97 _v_pal_idx::
   A298                      98 	.ds 1
   A299                      99 _v_frame_c::
   A299                     100 	.ds 1
   A29A                     101 _v_cycle_c::
   A29A                     102 	.ds 2
   A29C                     103 _v_edge_scrub_idx::
   A29C                     104 	.ds 1
                            105 ;--------------------------------------------------------
                            106 ; absolute external ram data
                            107 ;--------------------------------------------------------
                            108 	.area _DABS (ABS)
                            109 ;--------------------------------------------------------
                            110 ; global & static initialisations
                            111 ;--------------------------------------------------------
                            112 	.area _HOME
                            113 	.area _GSINIT
                            114 	.area _GSFINAL
                            115 	.area _GSINIT
                            116 ;--------------------------------------------------------
                            117 ; Home
                            118 ;--------------------------------------------------------
                            119 	.area _HOME
                            120 	.area _HOME
                            121 ;--------------------------------------------------------
                            122 ; code
                            123 ;--------------------------------------------------------
                            124 	.area _CODE
                            125 ;src/lib/video.c:58: void v_draw_logo() {
                            126 ;	---------------------------------
                            127 ; Function v_draw_logo
                            128 ; ---------------------------------
   320C                     129 _v_draw_logo::
                            130 ;src/lib/video.c:61: cpct_zx7b_decrunch_s(VIDEO_MEM_END, img_titles_end);
   320C 21 1D 55      [10]  131 	ld	hl, #(_img_titles + 0x013d)
   320F E5            [11]  132 	push	hl
   3210 21 FF FF      [10]  133 	ld	hl, #0xffff
   3213 E5            [11]  134 	push	hl
   3214 CD EB 90      [17]  135 	call	_cpct_zx7b_decrunch_s
   3217 C9            [10]  136 	ret
   3218                     137 _v_cells:
   3218 94 A1               138 	.dw _v_cell_buf_0
   321A B2 A1               139 	.dw _v_cell_buf_1
   321C D0 A1               140 	.dw _v_cell_buf_2
   321E EE A1               141 	.dw _v_cell_buf_3
   3220 0C A2               142 	.dw _v_cell_buf_4
   3222 2A A2               143 	.dw _v_cell_buf_5
   3224 48 A2               144 	.dw _v_cell_buf_6
   3226 66 A2               145 	.dw _v_cell_buf_7
   3228                     146 _v_spr_map:
   3228 01                  147 	.db #0x01	; 1
   3229 03                  148 	.db #0x03	; 3
   322A 05                  149 	.db #0x05	; 5
   322B 09                  150 	.db #0x09	; 9
   322C 0D                  151 	.db #0x0d	; 13
   322D 07                  152 	.db #0x07	; 7
   322E 0B                  153 	.db #0x0b	; 11
   322F 0F                  154 	.db #0x0f	; 15
   3230                     155 _launch_st:
   3230 0C                  156 	.db #0x0c	; 12
   3231 07                  157 	.db #0x07	; 7
                            158 ;src/lib/video.c:65: void v_init(void) {
                            159 ;	---------------------------------
                            160 ; Function v_init
                            161 ; ---------------------------------
   3232                     162 _v_init::
                            163 ;src/lib/video.c:68: cpct_disableFirmware();
   3232 CD 85 8C      [17]  164 	call	_cpct_disableFirmware
                            165 ;src/lib/video.c:69: cpct_setVideoMode(0);
   3235 2E 00         [ 7]  166 	ld	l, #0x00
   3237 CD D5 90      [17]  167 	call	_cpct_setVideoMode
                            168 ;src/lib/video.c:70: cpct_waitVSYNCStart();
   323A CD 1F 92      [17]  169 	call	_cpct_waitVSYNCStart
                            170 ;src/lib/video.c:71: cpct_clearScreen_f64(0);
   323D 21 00 40      [10]  171 	ld	hl, #0x4000
   3240 E5            [11]  172 	push	hl
   3241 26 00         [ 7]  173 	ld	h, #0x00
   3243 E5            [11]  174 	push	hl
   3244 26 C0         [ 7]  175 	ld	h, #0xc0
   3246 E5            [11]  176 	push	hl
   3247 CD E7 8E      [17]  177 	call	_cpct_memset_f64
   324A C9            [10]  178 	ret
                            179 ;src/lib/video.c:75: void v_blk_scr(void) {
                            180 ;	---------------------------------
                            181 ; Function v_blk_scr
                            182 ; ---------------------------------
   324B                     183 _v_blk_scr::
                            184 ;src/lib/video.c:82: cpct_removeInterruptHandler();
   324B CD 85 8C      [17]  185 	call	_cpct_removeInterruptHandler
                            186 ;src/lib/video.c:83: cpct_waitVSYNC();
   324E CD E3 90      [17]  187 	call	_cpct_waitVSYNC
                            188 ;src/lib/video.c:84: cpct_setPalette(blank_pal, sizeof(blank_pal));
   3251 21 10 00      [10]  189 	ld	hl, #0x0010
   3254 E5            [11]  190 	push	hl
   3255 21 64 32      [10]  191 	ld	hl, #_v_blk_scr_blank_pal_1_287
   3258 E5            [11]  192 	push	hl
   3259 CD 95 8C      [17]  193 	call	_cpct_setPalette
                            194 ;src/lib/video.c:85: cpct_setBorder(HW_BLACK);
   325C 21 10 14      [10]  195 	ld	hl, #0x1410
   325F E5            [11]  196 	push	hl
   3260 CD 43 8D      [17]  197 	call	_cpct_setPALColour
   3263 C9            [10]  198 	ret
   3264                     199 _v_blk_scr_blank_pal_1_287:
   3264 14                  200 	.db #0x14	; 20
   3265 14                  201 	.db #0x14	; 20
   3266 14                  202 	.db #0x14	; 20
   3267 14                  203 	.db #0x14	; 20
   3268 14                  204 	.db #0x14	; 20
   3269 14                  205 	.db #0x14	; 20
   326A 14                  206 	.db #0x14	; 20
   326B 14                  207 	.db #0x14	; 20
   326C 14                  208 	.db #0x14	; 20
   326D 14                  209 	.db #0x14	; 20
   326E 14                  210 	.db #0x14	; 20
   326F 14                  211 	.db #0x14	; 20
   3270 14                  212 	.db #0x14	; 20
   3271 14                  213 	.db #0x14	; 20
   3272 14                  214 	.db #0x14	; 20
   3273 14                  215 	.db #0x14	; 20
                            216 ;src/lib/video.c:89: void v_wipe_scr(bool dir) {
                            217 ;	---------------------------------
                            218 ; Function v_wipe_scr
                            219 ; ---------------------------------
   3274                     220 _v_wipe_scr::
                            221 ;src/lib/video.c:93: if (dir) {
   3274 21 02 00      [10]  222 	ld	hl, #2+0
   3277 39            [11]  223 	add	hl, sp
   3278 CB 46         [12]  224 	bit	0, (hl)
   327A 28 29         [12]  225 	jr	Z,00126$
                            226 ;src/lib/video.c:96: for (u8 x = 0; x < 80; x++) {
   327C 06 00         [ 7]  227 	ld	b, #0x00
   327E                     228 00111$:
   327E 78            [ 4]  229 	ld	a, b
   327F D6 50         [ 7]  230 	sub	a, #0x50
   3281 D0            [11]  231 	ret	NC
                            232 ;src/lib/video.c:97: if (x % 2 == 0) {
   3282 CB 40         [ 8]  233 	bit	0, b
   3284 20 1C         [12]  234 	jr	NZ,00112$
                            235 ;src/lib/video.c:98: cpct_waitVSYNC();
   3286 C5            [11]  236 	push	bc
   3287 CD E3 90      [17]  237 	call	_cpct_waitVSYNC
   328A C1            [10]  238 	pop	bc
                            239 ;src/lib/video.c:99: v_pos = v_get_pos(x, 0);
   328B C5            [11]  240 	push	bc
   328C AF            [ 4]  241 	xor	a, a
   328D F5            [11]  242 	push	af
   328E 33            [ 6]  243 	inc	sp
   328F C5            [11]  244 	push	bc
   3290 33            [ 6]  245 	inc	sp
   3291 CD 68 34      [17]  246 	call	_v_get_pos
   3294 F1            [10]  247 	pop	af
   3295 11 02 C8      [10]  248 	ld	de, #0xc802
   3298 D5            [11]  249 	push	de
   3299 11 00 00      [10]  250 	ld	de, #0x0000
   329C D5            [11]  251 	push	de
   329D E5            [11]  252 	push	hl
   329E CD 61 91      [17]  253 	call	_cpct_drawSolidBox
   32A1 C1            [10]  254 	pop	bc
   32A2                     255 00112$:
                            256 ;src/lib/video.c:96: for (u8 x = 0; x < 80; x++) {
   32A2 04            [ 4]  257 	inc	b
   32A3 18 D9         [12]  258 	jr	00111$
                            259 ;src/lib/video.c:106: for (u8 x = 78; x > 0; x--) {
   32A5                     260 00126$:
   32A5 0E 4E         [ 7]  261 	ld	c, #0x4e
   32A7                     262 00114$:
   32A7 79            [ 4]  263 	ld	a, c
   32A8 B7            [ 4]  264 	or	a, a
   32A9 C8            [11]  265 	ret	Z
                            266 ;src/lib/video.c:107: if (x % 2 == 0) {
   32AA CB 41         [ 8]  267 	bit	0, c
   32AC 20 1A         [12]  268 	jr	NZ,00115$
                            269 ;src/lib/video.c:108: cpct_waitVSYNC();
   32AE C5            [11]  270 	push	bc
   32AF CD E3 90      [17]  271 	call	_cpct_waitVSYNC
   32B2 C1            [10]  272 	pop	bc
                            273 ;src/lib/video.c:109: v_pos = v_get_pos(x, 0);
   32B3 C5            [11]  274 	push	bc
   32B4 AF            [ 4]  275 	xor	a, a
   32B5 47            [ 4]  276 	ld	b, a
   32B6 C5            [11]  277 	push	bc
   32B7 CD 68 34      [17]  278 	call	_v_get_pos
   32BA F1            [10]  279 	pop	af
   32BB 11 02 C8      [10]  280 	ld	de, #0xc802
   32BE D5            [11]  281 	push	de
   32BF 11 00 00      [10]  282 	ld	de, #0x0000
   32C2 D5            [11]  283 	push	de
   32C3 E5            [11]  284 	push	hl
   32C4 CD 61 91      [17]  285 	call	_cpct_drawSolidBox
   32C7 C1            [10]  286 	pop	bc
   32C8                     287 00115$:
                            288 ;src/lib/video.c:106: for (u8 x = 78; x > 0; x--) {
   32C8 0D            [ 4]  289 	dec	c
   32C9 18 DC         [12]  290 	jr	00114$
                            291 ;src/lib/video.c:117: void v_clr_scr(void) {
                            292 ;	---------------------------------
                            293 ; Function v_clr_scr
                            294 ; ---------------------------------
   32CB                     295 _v_clr_scr::
                            296 ;src/lib/video.c:119: cpct_waitVSYNCStart();
   32CB CD 1F 92      [17]  297 	call	_cpct_waitVSYNCStart
                            298 ;src/lib/video.c:120: cpct_clearScreen_f64(0);
   32CE 21 00 40      [10]  299 	ld	hl, #0x4000
   32D1 E5            [11]  300 	push	hl
   32D2 26 00         [ 7]  301 	ld	h, #0x00
   32D4 E5            [11]  302 	push	hl
   32D5 26 C0         [ 7]  303 	ld	h, #0xc0
   32D7 E5            [11]  304 	push	hl
   32D8 CD E7 8E      [17]  305 	call	_cpct_memset_f64
   32DB C9            [10]  306 	ret
                            307 ;src/lib/video.c:124: void v_print_c(const char *str, const u8 y, const pen_t pen) {
                            308 ;	---------------------------------
                            309 ; Function v_print_c
                            310 ; ---------------------------------
   32DC                     311 _v_print_c::
                            312 ;src/lib/video.c:126: u8 x = (40) - (strlen(str) * 2) / 2;
   32DC C1            [10]  313 	pop	bc
   32DD E1            [10]  314 	pop	hl
   32DE E5            [11]  315 	push	hl
   32DF C5            [11]  316 	push	bc
   32E0 E5            [11]  317 	push	hl
   32E1 CD 3C 91      [17]  318 	call	_strlen
   32E4 F1            [10]  319 	pop	af
   32E5 29            [11]  320 	add	hl, hl
   32E6 4D            [ 4]  321 	ld	c, l
   32E7 CB 3C         [ 8]  322 	srl	h
   32E9 CB 19         [ 8]  323 	rr	c
   32EB 3E 28         [ 7]  324 	ld	a, #0x28
   32ED 91            [ 4]  325 	sub	a, c
   32EE 47            [ 4]  326 	ld	b, a
                            327 ;src/lib/video.c:128: v_print(str, x, y, pen);
   32EF 21 05 00      [10]  328 	ld	hl, #5+0
   32F2 39            [11]  329 	add	hl, sp
   32F3 7E            [ 7]  330 	ld	a, (hl)
   32F4 F5            [11]  331 	push	af
   32F5 33            [ 6]  332 	inc	sp
   32F6 21 05 00      [10]  333 	ld	hl, #5+0
   32F9 39            [11]  334 	add	hl, sp
   32FA 7E            [ 7]  335 	ld	a, (hl)
   32FB F5            [11]  336 	push	af
   32FC 33            [ 6]  337 	inc	sp
   32FD C5            [11]  338 	push	bc
   32FE 33            [ 6]  339 	inc	sp
   32FF 21 05 00      [10]  340 	ld	hl, #5
   3302 39            [11]  341 	add	hl, sp
   3303 4E            [ 7]  342 	ld	c, (hl)
   3304 23            [ 6]  343 	inc	hl
   3305 46            [ 7]  344 	ld	b, (hl)
   3306 C5            [11]  345 	push	bc
   3307 CD 68 33      [17]  346 	call	_v_print
   330A F1            [10]  347 	pop	af
   330B F1            [10]  348 	pop	af
   330C 33            [ 6]  349 	inc	sp
   330D C9            [10]  350 	ret
                            351 ;src/lib/video.c:132: void v_print_n(const i64 num, const u8 x, const u8 y, const pen_t pen) {
                            352 ;	---------------------------------
                            353 ; Function v_print_n
                            354 ; ---------------------------------
   330E                     355 _v_print_n::
   330E DD E5         [15]  356 	push	ix
   3310 DD 21 00 00   [14]  357 	ld	ix,#0
   3314 DD 39         [15]  358 	add	ix,sp
   3316 21 D8 FF      [10]  359 	ld	hl, #-40
   3319 39            [11]  360 	add	hl, sp
   331A F9            [ 6]  361 	ld	sp, hl
                            362 ;src/lib/video.c:137: sprintf(str, "%lld", num);
   331B 21 00 00      [10]  363 	ld	hl, #0x0000
   331E 39            [11]  364 	add	hl, sp
   331F 4D            [ 4]  365 	ld	c, l
   3320 44            [ 4]  366 	ld	b, h
   3321 59            [ 4]  367 	ld	e, c
   3322 50            [ 4]  368 	ld	d, b
   3323 C5            [11]  369 	push	bc
   3324 DD 66 0B      [19]  370 	ld	h, 11 (ix)
   3327 DD 6E 0A      [19]  371 	ld	l, 10 (ix)
   332A E5            [11]  372 	push	hl
   332B DD 66 09      [19]  373 	ld	h, 9 (ix)
   332E DD 6E 08      [19]  374 	ld	l, 8 (ix)
   3331 E5            [11]  375 	push	hl
   3332 DD 66 07      [19]  376 	ld	h, 7 (ix)
   3335 DD 6E 06      [19]  377 	ld	l, 6 (ix)
   3338 E5            [11]  378 	push	hl
   3339 DD 66 05      [19]  379 	ld	h, 5 (ix)
   333C DD 6E 04      [19]  380 	ld	l, 4 (ix)
   333F E5            [11]  381 	push	hl
   3340 21 63 33      [10]  382 	ld	hl, #___str_0
   3343 E5            [11]  383 	push	hl
   3344 D5            [11]  384 	push	de
   3345 CD FC 8F      [17]  385 	call	_sprintf
   3348 21 0C 00      [10]  386 	ld	hl, #12
   334B 39            [11]  387 	add	hl, sp
   334C F9            [ 6]  388 	ld	sp, hl
   334D C1            [10]  389 	pop	bc
                            390 ;src/lib/video.c:138: v_print(str, x, y, pen);
   334E DD 66 0E      [19]  391 	ld	h, 14 (ix)
   3351 DD 6E 0D      [19]  392 	ld	l, 13 (ix)
   3354 E5            [11]  393 	push	hl
   3355 DD 7E 0C      [19]  394 	ld	a, 12 (ix)
   3358 F5            [11]  395 	push	af
   3359 33            [ 6]  396 	inc	sp
   335A C5            [11]  397 	push	bc
   335B CD 68 33      [17]  398 	call	_v_print
   335E DD F9         [10]  399 	ld	sp,ix
   3360 DD E1         [14]  400 	pop	ix
   3362 C9            [10]  401 	ret
   3363                     402 ___str_0:
   3363 25 6C 6C 64         403 	.ascii "%lld"
   3367 00                  404 	.db 0x00
                            405 ;src/lib/video.c:142: void v_print(const char *str, const u8 x, const u8 y, const pen_t pen) {
                            406 ;	---------------------------------
                            407 ; Function v_print
                            408 ; ---------------------------------
   3368                     409 _v_print::
   3368 DD E5         [15]  410 	push	ix
   336A DD 21 00 00   [14]  411 	ld	ix,#0
   336E DD 39         [15]  412 	add	ix,sp
   3370 F5            [11]  413 	push	af
   3371 F5            [11]  414 	push	af
                            415 ;src/lib/video.c:145: u8 cx = x, cy = y;
   3372 DD 7E 06      [19]  416 	ld	a, 6 (ix)
   3375 DD 77 FD      [19]  417 	ld	-3 (ix), a
   3378 DD 7E 07      [19]  418 	ld	a, 7 (ix)
   337B DD 77 FC      [19]  419 	ld	-4 (ix), a
                            420 ;src/lib/video.c:150: while (str[i] != '\0') {
   337E DD 7E 08      [19]  421 	ld	a, 8 (ix)
   3381 3D            [ 4]  422 	dec	a
   3382 20 04         [12]  423 	jr	NZ,00127$
   3384 3E 01         [ 7]  424 	ld	a,#0x01
   3386 18 01         [12]  425 	jr	00128$
   3388                     426 00127$:
   3388 AF            [ 4]  427 	xor	a,a
   3389                     428 00128$:
   3389 DD 77 FF      [19]  429 	ld	-1 (ix), a
   338C DD 7E 08      [19]  430 	ld	a, 8 (ix)
   338F D6 02         [ 7]  431 	sub	a, #0x02
   3391 20 04         [12]  432 	jr	NZ,00129$
   3393 3E 01         [ 7]  433 	ld	a,#0x01
   3395 18 01         [12]  434 	jr	00130$
   3397                     435 00129$:
   3397 AF            [ 4]  436 	xor	a,a
   3398                     437 00130$:
   3398 DD 77 FE      [19]  438 	ld	-2 (ix), a
   339B 11 00 00      [10]  439 	ld	de, #0x0000
   339E                     440 00105$:
   339E DD 6E 04      [19]  441 	ld	l,4 (ix)
   33A1 DD 66 05      [19]  442 	ld	h,5 (ix)
   33A4 19            [11]  443 	add	hl, de
   33A5 4E            [ 7]  444 	ld	c, (hl)
   33A6 79            [ 4]  445 	ld	a, c
   33A7 B7            [ 4]  446 	or	a, a
   33A8 28 57         [12]  447 	jr	Z,00108$
                            448 ;src/lib/video.c:153: switch (pen) {
   33AA DD 7E FF      [19]  449 	ld	a, -1 (ix)
   33AD B7            [ 4]  450 	or	a, a
   33AE 20 08         [12]  451 	jr	NZ,00101$
   33B0 DD 7E FE      [19]  452 	ld	a, -2 (ix)
   33B3 B7            [ 4]  453 	or	a, a
   33B4 20 07         [12]  454 	jr	NZ,00102$
   33B6 18 0A         [12]  455 	jr	00103$
                            456 ;src/lib/video.c:154: case FONT_BLUE:
   33B8                     457 00101$:
                            458 ;src/lib/video.c:155: offset = 96;
   33B8 21 60 00      [10]  459 	ld	hl, #0x0060
                            460 ;src/lib/video.c:156: break;
   33BB 18 08         [12]  461 	jr	00104$
                            462 ;src/lib/video.c:157: case FONT_WHITE:
   33BD                     463 00102$:
                            464 ;src/lib/video.c:158: offset = 96 + 96;
   33BD 21 C0 00      [10]  465 	ld	hl, #0x00c0
                            466 ;src/lib/video.c:159: break;
   33C0 18 03         [12]  467 	jr	00104$
                            468 ;src/lib/video.c:160: default:
   33C2                     469 00103$:
                            470 ;src/lib/video.c:161: offset = 0;
   33C2 21 00 00      [10]  471 	ld	hl, #0x0000
                            472 ;src/lib/video.c:163: };
   33C5                     473 00104$:
                            474 ;src/lib/video.c:164: idx = (int)str[i] - 32;
   33C5 06 00         [ 7]  475 	ld	b, #0x00
   33C7 79            [ 4]  476 	ld	a, c
   33C8 C6 E0         [ 7]  477 	add	a, #0xe0
   33CA 4F            [ 4]  478 	ld	c, a
   33CB 78            [ 4]  479 	ld	a, b
   33CC CE FF         [ 7]  480 	adc	a, #0xff
   33CE 47            [ 4]  481 	ld	b, a
                            482 ;src/lib/video.c:165: idx += offset;
   33CF 09            [11]  483 	add	hl,bc
                            484 ;src/lib/video.c:167: v_pos = v_get_pos(cx, cy);
   33D0 E5            [11]  485 	push	hl
   33D1 D5            [11]  486 	push	de
   33D2 DD 66 FC      [19]  487 	ld	h, -4 (ix)
   33D5 DD 6E FD      [19]  488 	ld	l, -3 (ix)
   33D8 E5            [11]  489 	push	hl
   33D9 CD 68 34      [17]  490 	call	_v_get_pos
   33DC F1            [10]  491 	pop	af
   33DD D1            [10]  492 	pop	de
   33DE C1            [10]  493 	pop	bc
                            494 ;src/lib/video.c:168: cpct_drawSprite(font_ts[idx], v_pos, 2, 6);
   33DF E5            [11]  495 	push	hl
   33E0 FD E1         [14]  496 	pop	iy
   33E2 69            [ 4]  497 	ld	l, c
   33E3 60            [ 4]  498 	ld	h, b
   33E4 29            [11]  499 	add	hl, hl
   33E5 01 3C 4F      [10]  500 	ld	bc, #_font_ts
   33E8 09            [11]  501 	add	hl, bc
   33E9 4E            [ 7]  502 	ld	c, (hl)
   33EA 23            [ 6]  503 	inc	hl
   33EB 46            [ 7]  504 	ld	b, (hl)
   33EC D5            [11]  505 	push	de
   33ED 21 02 06      [10]  506 	ld	hl, #0x0602
   33F0 E5            [11]  507 	push	hl
   33F1 FD E5         [15]  508 	push	iy
   33F3 C5            [11]  509 	push	bc
   33F4 CD 97 8D      [17]  510 	call	_cpct_drawSprite
   33F7 D1            [10]  511 	pop	de
                            512 ;src/lib/video.c:171: cx = cx + LINE_P_W;
   33F8 DD 34 FD      [23]  513 	inc	-3 (ix)
   33FB DD 34 FD      [23]  514 	inc	-3 (ix)
                            515 ;src/lib/video.c:172: i++;
   33FE 13            [ 6]  516 	inc	de
   33FF 18 9D         [12]  517 	jr	00105$
   3401                     518 00108$:
   3401 DD F9         [10]  519 	ld	sp, ix
   3403 DD E1         [14]  520 	pop	ix
   3405 C9            [10]  521 	ret
                            522 ;src/lib/video.c:177: void v_reset_pal(void) {
                            523 ;	---------------------------------
                            524 ; Function v_reset_pal
                            525 ; ---------------------------------
   3406                     526 _v_reset_pal::
                            527 ;src/lib/video.c:187: cpct_waitVSYNC();
   3406 CD E3 90      [17]  528 	call	_cpct_waitVSYNC
                            529 ;src/lib/video.c:188: cpct_setPalette(normal_pal, sizeof(normal_pal));
   3409 21 10 00      [10]  530 	ld	hl, #0x0010
   340C E5            [11]  531 	push	hl
   340D 21 1C 34      [10]  532 	ld	hl, #_v_reset_pal_normal_pal_1_309
   3410 E5            [11]  533 	push	hl
   3411 CD 95 8C      [17]  534 	call	_cpct_setPalette
                            535 ;src/lib/video.c:189: cpct_setBorder(HW_BLACK);
   3414 21 10 14      [10]  536 	ld	hl, #0x1410
   3417 E5            [11]  537 	push	hl
   3418 CD 43 8D      [17]  538 	call	_cpct_setPALColour
   341B C9            [10]  539 	ret
   341C                     540 _v_reset_pal_normal_pal_1_309:
   341C 14                  541 	.db #0x14	; 20
   341D 15                  542 	.db #0x15	; 21
   341E 1C                  543 	.db #0x1c	; 28
   341F 18                  544 	.db #0x18	; 24
   3420 0C                  545 	.db #0x0c	; 12
   3421 16                  546 	.db #0x16	; 22
   3422 17                  547 	.db #0x17	; 23
   3423 00                  548 	.db #0x00	; 0
   3424 1F                  549 	.db #0x1f	; 31
   3425 0E                  550 	.db #0x0e	; 14
   3426 0F                  551 	.db #0x0f	; 15
   3427 12                  552 	.db #0x12	; 18
   3428 13                  553 	.db #0x13	; 19
   3429 0A                  554 	.db #0x0a	; 10
   342A 03                  555 	.db #0x03	; 3
   342B 0B                  556 	.db #0x0b	; 11
                            557 ;src/lib/video.c:193: void v_reset_pal_v(void) {
                            558 ;	---------------------------------
                            559 ; Function v_reset_pal_v
                            560 ; ---------------------------------
   342C                     561 _v_reset_pal_v::
                            562 ;src/lib/video.c:201: cpct_waitVSYNC();
   342C CD E3 90      [17]  563 	call	_cpct_waitVSYNC
                            564 ;src/lib/video.c:202: cpct_setPalette(victory_pal, sizeof(victory_pal));
   342F 21 10 00      [10]  565 	ld	hl, #0x0010
   3432 E5            [11]  566 	push	hl
   3433 21 42 34      [10]  567 	ld	hl, #_v_reset_pal_v_victory_pal_1_311
   3436 E5            [11]  568 	push	hl
   3437 CD 95 8C      [17]  569 	call	_cpct_setPalette
                            570 ;src/lib/video.c:203: cpct_setBorder(HW_BLACK);
   343A 21 10 14      [10]  571 	ld	hl, #0x1410
   343D E5            [11]  572 	push	hl
   343E CD 43 8D      [17]  573 	call	_cpct_setPALColour
   3441 C9            [10]  574 	ret
   3442                     575 _v_reset_pal_v_victory_pal_1_311:
   3442 14                  576 	.db #0x14	; 20
   3443 1C                  577 	.db #0x1c	; 28
   3444 00                  578 	.db #0x00	; 0
   3445 04                  579 	.db #0x04	; 4
   3446 17                  580 	.db #0x17	; 23
   3447 0B                  581 	.db #0x0b	; 11
   3448 06                  582 	.db #0x06	; 6
   3449 0C                  583 	.db #0x0c	; 12
   344A 1E                  584 	.db #0x1e	; 30
   344B 07                  585 	.db #0x07	; 7
   344C 18                  586 	.db #0x18	; 24
   344D 0E                  587 	.db #0x0e	; 14
   344E 1F                  588 	.db #0x1f	; 31
   344F 1B                  589 	.db #0x1b	; 27
   3450 03                  590 	.db #0x03	; 3
   3451 05                  591 	.db #0x05	; 5
                            592 ;src/lib/video.c:207: void v_wait_VSYNC(u8 n) {
                            593 ;	---------------------------------
                            594 ; Function v_wait_VSYNC
                            595 ; ---------------------------------
   3452                     596 _v_wait_VSYNC::
                            597 ;src/lib/video.c:209: do {
   3452 21 02 00      [10]  598 	ld	hl, #2+0
   3455 39            [11]  599 	add	hl, sp
   3456 4E            [ 7]  600 	ld	c, (hl)
   3457                     601 00103$:
                            602 ;src/lib/video.c:210: cpct_waitVSYNC();
   3457 C5            [11]  603 	push	bc
   3458 CD E3 90      [17]  604 	call	_cpct_waitVSYNC
   345B C1            [10]  605 	pop	bc
                            606 ;src/lib/video.c:211: if (--n) {
   345C 0D            [ 4]  607 	dec	c
   345D 79            [ 4]  608 	ld	a, c
   345E B7            [ 4]  609 	or	a, a
   345F 28 02         [12]  610 	jr	Z,00104$
                            611 ;src/lib/video.c:212: __asm__("halt");
   3461 76            [ 4]  612 	halt
                            613 ;src/lib/video.c:213: __asm__("halt");
   3462 76            [ 4]  614 	halt
   3463                     615 00104$:
                            616 ;src/lib/video.c:215: } while (n);
   3463 79            [ 4]  617 	ld	a, c
   3464 B7            [ 4]  618 	or	a, a
   3465 20 F0         [12]  619 	jr	NZ,00103$
   3467 C9            [10]  620 	ret
                            621 ;src/lib/video.c:219: inline u8 *v_get_pos(const u8 x, const u8 y) {
                            622 ;	---------------------------------
                            623 ; Function v_get_pos
                            624 ; ---------------------------------
   3468                     625 _v_get_pos::
                            626 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3468 21 03 00      [10]  627 	ld	hl, #3+0
   346B 39            [11]  628 	add	hl, sp
   346C 7E            [ 7]  629 	ld	a, (hl)
   346D F5            [11]  630 	push	af
   346E 33            [ 6]  631 	inc	sp
   346F 21 03 00      [10]  632 	ld	hl, #3+0
   3472 39            [11]  633 	add	hl, sp
   3473 7E            [ 7]  634 	ld	a, (hl)
   3474 F5            [11]  635 	push	af
   3475 33            [ 6]  636 	inc	sp
   3476 21 00 C0      [10]  637 	ld	hl, #0xc000
   3479 E5            [11]  638 	push	hl
   347A CD 09 92      [17]  639 	call	_cpct_getScreenPtr
   347D C9            [10]  640 	ret
                            641 ;src/lib/video.c:225: void v_flash_brd(u8 col, u16 n) {
                            642 ;	---------------------------------
                            643 ; Function v_flash_brd
                            644 ; ---------------------------------
   347E                     645 _v_flash_brd::
                            646 ;src/lib/video.c:227: cpct_setPALColour(16, col);
   347E 21 02 00      [10]  647 	ld	hl, #2+0
   3481 39            [11]  648 	add	hl, sp
   3482 56            [ 7]  649 	ld	d, (hl)
   3483 1E 10         [ 7]  650 	ld	e,#0x10
   3485 D5            [11]  651 	push	de
   3486 CD 43 8D      [17]  652 	call	_cpct_setPALColour
                            653 ;src/lib/video.c:228: u_wait(n * 15);
   3489 21 03 00      [10]  654 	ld	hl, #3
   348C 39            [11]  655 	add	hl, sp
   348D 4E            [ 7]  656 	ld	c, (hl)
   348E 23            [ 6]  657 	inc	hl
   348F 46            [ 7]  658 	ld	b, (hl)
   3490 69            [ 4]  659 	ld	l, c
   3491 60            [ 4]  660 	ld	h, b
   3492 29            [11]  661 	add	hl, hl
   3493 09            [11]  662 	add	hl, bc
   3494 29            [11]  663 	add	hl, hl
   3495 09            [11]  664 	add	hl, bc
   3496 29            [11]  665 	add	hl, hl
   3497 09            [11]  666 	add	hl, bc
   3498 E5            [11]  667 	push	hl
   3499 CD E4 2A      [17]  668 	call	_u_wait
                            669 ;src/lib/video.c:229: cpct_setPALColour(16, HW_BLACK);
   349C 21 10 14      [10]  670 	ld	hl, #0x1410
   349F E3            [19]  671 	ex	(sp),hl
   34A0 CD 43 8D      [17]  672 	call	_cpct_setPALColour
   34A3 C9            [10]  673 	ret
                            674 ;src/lib/video.c:233: void v_reset_timers(void) {
                            675 ;	---------------------------------
                            676 ; Function v_reset_timers
                            677 ; ---------------------------------
   34A4                     678 _v_reset_timers::
                            679 ;src/lib/video.c:235: v_int_idx = 0;
   34A4 21 97 A2      [10]  680 	ld	hl,#_v_int_idx + 0
   34A7 36 00         [10]  681 	ld	(hl), #0x00
                            682 ;src/lib/video.c:236: v_pal_idx = 0;
   34A9 21 98 A2      [10]  683 	ld	hl,#_v_pal_idx + 0
   34AC 36 00         [10]  684 	ld	(hl), #0x00
                            685 ;src/lib/video.c:237: v_frame_c = 0;
   34AE 21 99 A2      [10]  686 	ld	hl,#_v_frame_c + 0
   34B1 36 00         [10]  687 	ld	(hl), #0x00
   34B3 C9            [10]  688 	ret
                            689 ;src/lib/video.c:241: void v_interrupt(void) {
                            690 ;	---------------------------------
                            691 ; Function v_interrupt
                            692 ; ---------------------------------
   34B4                     693 _v_interrupt::
                            694 ;src/lib/video.c:270: if (v_int_idx == 0)
   34B4 3A 97 A2      [13]  695 	ld	a,(#_v_int_idx + 0)
   34B7 B7            [ 4]  696 	or	a, a
   34B8 20 1A         [12]  697 	jr	NZ,00104$
                            698 ;src/lib/video.c:271: cpct_setPalette(anim_pal[v_pal_idx], 9);
   34BA 01 6F 35      [10]  699 	ld	bc, #_v_interrupt_anim_pal_1_323+0
   34BD ED 5B 98 A2   [20]  700 	ld	de, (_v_pal_idx)
   34C1 16 00         [ 7]  701 	ld	d, #0x00
   34C3 6B            [ 4]  702 	ld	l, e
   34C4 62            [ 4]  703 	ld	h, d
   34C5 29            [11]  704 	add	hl, hl
   34C6 29            [11]  705 	add	hl, hl
   34C7 29            [11]  706 	add	hl, hl
   34C8 19            [11]  707 	add	hl, de
   34C9 09            [11]  708 	add	hl, bc
   34CA 01 09 00      [10]  709 	ld	bc, #0x0009
   34CD C5            [11]  710 	push	bc
   34CE E5            [11]  711 	push	hl
   34CF CD 95 8C      [17]  712 	call	_cpct_setPalette
   34D2 18 11         [12]  713 	jr	00105$
   34D4                     714 00104$:
                            715 ;src/lib/video.c:272: else if (v_int_idx == 1)
   34D4 3A 97 A2      [13]  716 	ld	a,(#_v_int_idx + 0)
   34D7 3D            [ 4]  717 	dec	a
   34D8 20 0B         [12]  718 	jr	NZ,00105$
                            719 ;src/lib/video.c:273: cpct_setPalette(fixed_pal, 16);
   34DA 21 10 00      [10]  720 	ld	hl, #0x0010
   34DD E5            [11]  721 	push	hl
   34DE 21 AE 35      [10]  722 	ld	hl, #_v_interrupt_fixed_pal_1_323
   34E1 E5            [11]  723 	push	hl
   34E2 CD 95 8C      [17]  724 	call	_cpct_setPalette
   34E5                     725 00105$:
                            726 ;src/lib/video.c:275: if (v_frame_c == 0)
   34E5 3A 99 A2      [13]  727 	ld	a,(#_v_frame_c + 0)
   34E8 B7            [ 4]  728 	or	a, a
   34E9 20 18         [12]  729 	jr	NZ,00107$
                            730 ;src/lib/video.c:276: v_pal_idx = ++v_pal_idx % 7;
   34EB 21 98 A2      [10]  731 	ld	hl, #_v_pal_idx+0
   34EE 34            [11]  732 	inc	(hl)
   34EF 3E 07         [ 7]  733 	ld	a, #0x07
   34F1 F5            [11]  734 	push	af
   34F2 33            [ 6]  735 	inc	sp
   34F3 3A 98 A2      [13]  736 	ld	a, (_v_pal_idx)
   34F6 F5            [11]  737 	push	af
   34F7 33            [ 6]  738 	inc	sp
   34F8 CD 3C 8E      [17]  739 	call	__moduchar
   34FB F1            [10]  740 	pop	af
   34FC FD 21 98 A2   [14]  741 	ld	iy, #_v_pal_idx
   3500 FD 75 00      [19]  742 	ld	0 (iy), l
   3503                     743 00107$:
                            744 ;src/lib/video.c:279: if (v_int_idx == 2)
   3503 3A 97 A2      [13]  745 	ld	a,(#_v_int_idx + 0)
   3506 D6 02         [ 7]  746 	sub	a, #0x02
   3508 20 03         [12]  747 	jr	NZ,00109$
                            748 ;src/lib/video.c:280: cpct_scanKeyboard_if();
   350A CD 6D 90      [17]  749 	call	_cpct_scanKeyboard_if
   350D                     750 00109$:
                            751 ;src/lib/video.c:283: if (t_in_titles && g_music_sfx)
   350D 21 82 A0      [10]  752 	ld	hl,#_t_in_titles+0
   3510 CB 46         [12]  753 	bit	0, (hl)
   3512 28 11         [12]  754 	jr	Z,00113$
   3514 21 EA 9D      [10]  755 	ld	hl,#_g_music_sfx+0
   3517 CB 46         [12]  756 	bit	0, (hl)
   3519 28 0A         [12]  757 	jr	Z,00113$
                            758 ;src/lib/video.c:284: if (v_int_idx == 3)
   351B 3A 97 A2      [13]  759 	ld	a,(#_v_int_idx + 0)
   351E D6 03         [ 7]  760 	sub	a, #0x03
   3520 20 03         [12]  761 	jr	NZ,00113$
                            762 ;src/lib/video.c:285: PlaySound();
   3522 CD 13 69      [17]  763 	call	_PlaySound
   3525                     764 00113$:
                            765 ;src/lib/video.c:288: v_int_idx = ++v_int_idx % 6;
   3525 21 97 A2      [10]  766 	ld	hl, #_v_int_idx+0
   3528 34            [11]  767 	inc	(hl)
   3529 3E 06         [ 7]  768 	ld	a, #0x06
   352B F5            [11]  769 	push	af
   352C 33            [ 6]  770 	inc	sp
   352D 3A 97 A2      [13]  771 	ld	a, (_v_int_idx)
   3530 F5            [11]  772 	push	af
   3531 33            [ 6]  773 	inc	sp
   3532 CD 3C 8E      [17]  774 	call	__moduchar
   3535 F1            [10]  775 	pop	af
   3536 FD 21 97 A2   [14]  776 	ld	iy, #_v_int_idx
   353A FD 75 00      [19]  777 	ld	0 (iy), l
                            778 ;src/lib/video.c:289: v_frame_c = ++v_frame_c % 50;
   353D 21 99 A2      [10]  779 	ld	hl, #_v_frame_c+0
   3540 34            [11]  780 	inc	(hl)
   3541 3E 32         [ 7]  781 	ld	a, #0x32
   3543 F5            [11]  782 	push	af
   3544 33            [ 6]  783 	inc	sp
   3545 3A 99 A2      [13]  784 	ld	a, (_v_frame_c)
   3548 F5            [11]  785 	push	af
   3549 33            [ 6]  786 	inc	sp
   354A CD 3C 8E      [17]  787 	call	__moduchar
                            788 ;src/lib/video.c:290: v_cycle_c = ++v_cycle_c % 12000;
   354D 7D            [ 4]  789 	ld	a,l
   354E 32 99 A2      [13]  790 	ld	(#_v_frame_c + 0),a
   3551 F1            [10]  791 	pop	af
   3552 FD 21 9A A2   [14]  792 	ld	iy,#_v_cycle_c
   3556 FD 34 00      [23]  793 	inc	0 (iy)
   3559 20 03         [12]  794 	jr	NZ,00151$
   355B FD 34 01      [23]  795 	inc	1 (iy)
   355E                     796 00151$:
   355E 21 E0 2E      [10]  797 	ld	hl, #0x2ee0
   3561 E5            [11]  798 	push	hl
   3562 2A 9A A2      [16]  799 	ld	hl, (_v_cycle_c)
   3565 E5            [11]  800 	push	hl
   3566 CD 48 8E      [17]  801 	call	__moduint
   3569 F1            [10]  802 	pop	af
   356A F1            [10]  803 	pop	af
   356B 22 9A A2      [16]  804 	ld	(_v_cycle_c), hl
   356E C9            [10]  805 	ret
   356F                     806 _v_interrupt_anim_pal_1_323:
   356F 14                  807 	.db #0x14	; 20
   3570 0C                  808 	.db #0x0c	; 12
   3571 15                  809 	.db #0x15	; 21
   3572 17                  810 	.db #0x17	; 23
   3573 13                  811 	.db #0x13	; 19
   3574 0B                  812 	.db #0x0b	; 11
   3575 13                  813 	.db #0x13	; 19
   3576 17                  814 	.db #0x17	; 23
   3577 15                  815 	.db #0x15	; 21
   3578 14                  816 	.db #0x14	; 20
   3579 0C                  817 	.db #0x0c	; 12
   357A 15                  818 	.db #0x15	; 21
   357B 15                  819 	.db #0x15	; 21
   357C 17                  820 	.db #0x17	; 23
   357D 13                  821 	.db #0x13	; 19
   357E 0B                  822 	.db #0x0b	; 11
   357F 13                  823 	.db #0x13	; 19
   3580 17                  824 	.db #0x17	; 23
   3581 14                  825 	.db #0x14	; 20
   3582 0C                  826 	.db #0x0c	; 12
   3583 17                  827 	.db #0x17	; 23
   3584 15                  828 	.db #0x15	; 21
   3585 15                  829 	.db #0x15	; 21
   3586 17                  830 	.db #0x17	; 23
   3587 13                  831 	.db #0x13	; 19
   3588 0B                  832 	.db #0x0b	; 11
   3589 13                  833 	.db #0x13	; 19
   358A 14                  834 	.db #0x14	; 20
   358B 0C                  835 	.db #0x0c	; 12
   358C 13                  836 	.db #0x13	; 19
   358D 17                  837 	.db #0x17	; 23
   358E 15                  838 	.db #0x15	; 21
   358F 15                  839 	.db #0x15	; 21
   3590 17                  840 	.db #0x17	; 23
   3591 13                  841 	.db #0x13	; 19
   3592 0B                  842 	.db #0x0b	; 11
   3593 14                  843 	.db #0x14	; 20
   3594 0C                  844 	.db #0x0c	; 12
   3595 0B                  845 	.db #0x0b	; 11
   3596 13                  846 	.db #0x13	; 19
   3597 17                  847 	.db #0x17	; 23
   3598 15                  848 	.db #0x15	; 21
   3599 15                  849 	.db #0x15	; 21
   359A 17                  850 	.db #0x17	; 23
   359B 13                  851 	.db #0x13	; 19
   359C 14                  852 	.db #0x14	; 20
   359D 0C                  853 	.db #0x0c	; 12
   359E 13                  854 	.db #0x13	; 19
   359F 0B                  855 	.db #0x0b	; 11
   35A0 13                  856 	.db #0x13	; 19
   35A1 17                  857 	.db #0x17	; 23
   35A2 15                  858 	.db #0x15	; 21
   35A3 15                  859 	.db #0x15	; 21
   35A4 17                  860 	.db #0x17	; 23
   35A5 14                  861 	.db #0x14	; 20
   35A6 0C                  862 	.db #0x0c	; 12
   35A7 17                  863 	.db #0x17	; 23
   35A8 13                  864 	.db #0x13	; 19
   35A9 0B                  865 	.db #0x0b	; 11
   35AA 13                  866 	.db #0x13	; 19
   35AB 17                  867 	.db #0x17	; 23
   35AC 15                  868 	.db #0x15	; 21
   35AD 15                  869 	.db #0x15	; 21
   35AE                     870 _v_interrupt_fixed_pal_1_323:
   35AE 14                  871 	.db #0x14	; 20
   35AF 15                  872 	.db #0x15	; 21
   35B0 1C                  873 	.db #0x1c	; 28
   35B1 18                  874 	.db #0x18	; 24
   35B2 0C                  875 	.db #0x0c	; 12
   35B3 16                  876 	.db #0x16	; 22
   35B4 17                  877 	.db #0x17	; 23
   35B5 00                  878 	.db #0x00	; 0
   35B6 1F                  879 	.db #0x1f	; 31
   35B7 0E                  880 	.db #0x0e	; 14
   35B8 0F                  881 	.db #0x0f	; 15
   35B9 12                  882 	.db #0x12	; 18
   35BA 13                  883 	.db #0x13	; 19
   35BB 0A                  884 	.db #0x0a	; 10
   35BC 03                  885 	.db #0x03	; 3
   35BD 0B                  886 	.db #0x0b	; 11
                            887 ;src/lib/video.c:294: void v_draw_launch(void) {
                            888 ;	---------------------------------
                            889 ; Function v_draw_launch
                            890 ; ---------------------------------
   35BE                     891 _v_draw_launch::
                            892 ;src/lib/video.c:299: GRID_LOC_Y + (launch_st.y * GRID_P_H) + 4);
   35BE 3A 31 32      [13]  893 	ld	a, (#_launch_st + 1)
   35C1 4F            [ 4]  894 	ld	c, a
   35C2 87            [ 4]  895 	add	a, a
   35C3 87            [ 4]  896 	add	a, a
   35C4 81            [ 4]  897 	add	a, c
   35C5 87            [ 4]  898 	add	a, a
   35C6 C6 16         [ 7]  899 	add	a, #0x16
   35C8 57            [ 4]  900 	ld	d, a
                            901 ;src/lib/video.c:298: v_pos = v_get_pos(GRID_LOC_X + (launch_st.x * GRID_P_W) - 2,
   35C9 3A 30 32      [13]  902 	ld	a, (#_launch_st + 0)
   35CC 4F            [ 4]  903 	ld	c, a
   35CD 87            [ 4]  904 	add	a, a
   35CE 81            [ 4]  905 	add	a, c
                            906 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   35CF 5F            [ 4]  907 	ld	e,a
   35D0 D5            [11]  908 	push	de
   35D1 21 00 C0      [10]  909 	ld	hl, #0xc000
   35D4 E5            [11]  910 	push	hl
   35D5 CD 09 92      [17]  911 	call	_cpct_getScreenPtr
                            912 ;src/lib/video.c:299: GRID_LOC_Y + (launch_st.y * GRID_P_H) + 4);
                            913 ;src/lib/video.c:301: cpct_drawSpriteMasked(img_launch, v_pos, 7, 20);
   35D8 01 6F 66      [10]  914 	ld	bc, #_img_launch+0
   35DB 11 07 14      [10]  915 	ld	de, #0x1407
   35DE D5            [11]  916 	push	de
   35DF E5            [11]  917 	push	hl
   35E0 C5            [11]  918 	push	bc
   35E1 CD B8 8E      [17]  919 	call	_cpct_drawSpriteMasked
   35E4 C9            [10]  920 	ret
                            921 ;src/lib/video.c:305: void v_draw_player(void) {
                            922 ;	---------------------------------
                            923 ; Function v_draw_player
                            924 ; ---------------------------------
   35E5                     925 _v_draw_player::
   35E5 DD E5         [15]  926 	push	ix
   35E7 DD 21 00 00   [14]  927 	ld	ix,#0
   35EB DD 39         [15]  928 	add	ix,sp
   35ED 21 ED FF      [10]  929 	ld	hl, #-19
   35F0 39            [11]  930 	add	hl, sp
   35F1 F9            [ 6]  931 	ld	sp, hl
                            932 ;src/lib/video.c:314: if (!g_player.explode) {
   35F2 3A F8 9F      [13]  933 	ld	a,(#_g_player + 8)
   35F5 DD 77 FD      [19]  934 	ld	-3 (ix), a
                            935 ;src/lib/video.c:315: v_pos = v_get_pos(g_player.sx, g_player.sy);
   35F8 3A F5 9F      [13]  936 	ld	a,(#_g_player + 5)
   35FB DD 77 FA      [19]  937 	ld	-6 (ix), a
   35FE 3A F4 9F      [13]  938 	ld	a,(#_g_player + 4)
   3601 DD 77 F9      [19]  939 	ld	-7 (ix), a
                            940 ;src/lib/video.c:314: if (!g_player.explode) {
   3604 DD CB FD 46   [20]  941 	bit	0, -3 (ix)
   3608 20 43         [12]  942 	jr	NZ,00102$
                            943 ;src/lib/video.c:315: v_pos = v_get_pos(g_player.sx, g_player.sy);
   360A DD 56 FA      [19]  944 	ld	d, -6 (ix)
                            945 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   360D DD 5E F9      [19]  946 	ld	e, -7 (ix)
   3610 D5            [11]  947 	push	de
   3611 21 00 C0      [10]  948 	ld	hl, #0xc000
   3614 E5            [11]  949 	push	hl
   3615 CD 09 92      [17]  950 	call	_cpct_getScreenPtr
   3618 4D            [ 4]  951 	ld	c, l
   3619 44            [ 4]  952 	ld	b, h
                            953 ;src/lib/video.c:315: v_pos = v_get_pos(g_player.sx, g_player.sy);
                            954 ;src/lib/video.c:316: idx = g_player.boost ? spr_idx[g_player.dir] : b_spr_idx[g_player.dir];
   361A 21 F7 9F      [10]  955 	ld	hl, #_g_player + 7
   361D 5E            [ 7]  956 	ld	e, (hl)
   361E 3A F6 9F      [13]  957 	ld	a, (#_g_player + 6)
   3621 6F            [ 4]  958 	ld	l, a
   3622 17            [ 4]  959 	rla
   3623 9F            [ 4]  960 	sbc	a, a
   3624 67            [ 4]  961 	ld	h, a
   3625 CB 43         [ 8]  962 	bit	0, e
   3627 28 07         [12]  963 	jr	Z,00111$
   3629 11 0C 38      [10]  964 	ld	de, #_v_draw_player_spr_idx_1_330+0
   362C 19            [11]  965 	add	hl, de
   362D 6E            [ 7]  966 	ld	l, (hl)
   362E 18 07         [12]  967 	jr	00112$
   3630                     968 00111$:
   3630 11 10 38      [10]  969 	ld	de, #_v_draw_player_b_spr_idx_1_330+0
   3633 19            [11]  970 	add	hl,de
   3634 EB            [ 4]  971 	ex	de,hl
   3635 1A            [ 7]  972 	ld	a, (de)
   3636 6F            [ 4]  973 	ld	l, a
   3637                     974 00112$:
                            975 ;src/lib/video.c:317: cpct_drawSpriteMasked(player_ts[idx], v_pos, SZ_PLAYER_PX, SZ_PLAYER_PY);
   3637 11 84 73      [10]  976 	ld	de, #_player_ts+0
   363A 26 00         [ 7]  977 	ld	h, #0x00
   363C 29            [11]  978 	add	hl, hl
   363D 19            [11]  979 	add	hl, de
   363E 5E            [ 7]  980 	ld	e, (hl)
   363F 23            [ 6]  981 	inc	hl
   3640 56            [ 7]  982 	ld	d, (hl)
   3641 21 05 14      [10]  983 	ld	hl, #0x1405
   3644 E5            [11]  984 	push	hl
   3645 C5            [11]  985 	push	bc
   3646 D5            [11]  986 	push	de
   3647 CD B8 8E      [17]  987 	call	_cpct_drawSpriteMasked
   364A C3 07 38      [10]  988 	jp	00109$
   364D                     989 00102$:
                            990 ;src/lib/video.c:319: ex = g_player.sx;
                            991 ;src/lib/video.c:320: ey = g_player.sy;
                            992 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   364D DD 66 FA      [19]  993 	ld	h, -6 (ix)
   3650 DD 6E F9      [19]  994 	ld	l, -7 (ix)
   3653 E5            [11]  995 	push	hl
   3654 21 00 C0      [10]  996 	ld	hl, #0xc000
   3657 E5            [11]  997 	push	hl
   3658 CD 09 92      [17]  998 	call	_cpct_getScreenPtr
   365B DD 74 F0      [19]  999 	ld	-16 (ix), h
   365E DD 75 EF      [19] 1000 	ld	-17 (ix), l
   3661 DD 75 FE      [19] 1001 	ld	-2 (ix), l
   3664 DD 7E F0      [19] 1002 	ld	a, -16 (ix)
   3667 DD 77 FF      [19] 1003 	ld	-1 (ix), a
                           1004 ;src/lib/video.c:322: cpct_drawSpriteMasked(explode_ts[g_player.explode_f], e_pos, SZ_GRID_PX,
   366A 3A F9 9F      [13] 1005 	ld	a,(#(_g_player + 0x0009) + 0)
   366D DD 77 FD      [19] 1006 	ld	-3 (ix), a
   3670 DD 77 FB      [19] 1007 	ld	-5 (ix), a
   3673 DD 36 FC 00   [19] 1008 	ld	-4 (ix), #0x00
   3677 DD CB FB 26   [23] 1009 	sla	-5 (ix)
   367B DD CB FC 16   [23] 1010 	rl	-4 (ix)
   367F 3E CC         [ 7] 1011 	ld	a, #<(_explode_ts)
   3681 DD 86 FB      [19] 1012 	add	a, -5 (ix)
   3684 DD 77 FB      [19] 1013 	ld	-5 (ix), a
   3687 3E 7C         [ 7] 1014 	ld	a, #>(_explode_ts)
   3689 DD 8E FC      [19] 1015 	adc	a, -4 (ix)
   368C DD 77 FC      [19] 1016 	ld	-4 (ix), a
   368F DD 6E FB      [19] 1017 	ld	l,-5 (ix)
   3692 DD 66 FC      [19] 1018 	ld	h,-4 (ix)
   3695 7E            [ 7] 1019 	ld	a, (hl)
   3696 DD 77 FB      [19] 1020 	ld	-5 (ix), a
   3699 23            [ 6] 1021 	inc	hl
   369A 7E            [ 7] 1022 	ld	a, (hl)
   369B DD 77 FC      [19] 1023 	ld	-4 (ix), a
   369E 21 03 0A      [10] 1024 	ld	hl, #0x0a03
   36A1 E5            [11] 1025 	push	hl
   36A2 DD 6E FE      [19] 1026 	ld	l,-2 (ix)
   36A5 DD 66 FF      [19] 1027 	ld	h,-1 (ix)
   36A8 E5            [11] 1028 	push	hl
   36A9 DD 6E FB      [19] 1029 	ld	l,-5 (ix)
   36AC DD 66 FC      [19] 1030 	ld	h,-4 (ix)
   36AF E5            [11] 1031 	push	hl
   36B0 CD B8 8E      [17] 1032 	call	_cpct_drawSpriteMasked
                           1033 ;src/lib/video.c:324: ex += SZ_GRID_PX;
   36B3 DD 7E F9      [19] 1034 	ld	a, -7 (ix)
   36B6 C6 03         [ 7] 1035 	add	a, #0x03
   36B8 DD 77 F8      [19] 1036 	ld	-8 (ix), a
                           1037 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   36BB DD 66 FA      [19] 1038 	ld	h, -6 (ix)
   36BE DD 6E F8      [19] 1039 	ld	l, -8 (ix)
   36C1 E5            [11] 1040 	push	hl
   36C2 21 00 C0      [10] 1041 	ld	hl, #0xc000
   36C5 E5            [11] 1042 	push	hl
   36C6 CD 09 92      [17] 1043 	call	_cpct_getScreenPtr
   36C9 DD 74 EE      [19] 1044 	ld	-18 (ix), h
   36CC DD 75 ED      [19] 1045 	ld	-19 (ix), l
   36CF DD 75 FB      [19] 1046 	ld	-5 (ix), l
   36D2 DD 7E EE      [19] 1047 	ld	a, -18 (ix)
   36D5 DD 77 FC      [19] 1048 	ld	-4 (ix), a
                           1049 ;src/lib/video.c:326: cpct_drawSpriteMasked(explode_ts[g_player.explode_f], e_pos, SZ_GRID_PX,
   36D8 3A F9 9F      [13] 1050 	ld	a,(#(_g_player + 0x0009) + 0)
   36DB DD 77 FE      [19] 1051 	ld	-2 (ix), a
   36DE DD 77 FE      [19] 1052 	ld	-2 (ix), a
   36E1 DD 36 FF 00   [19] 1053 	ld	-1 (ix), #0x00
   36E5 DD CB FE 26   [23] 1054 	sla	-2 (ix)
   36E9 DD CB FF 16   [23] 1055 	rl	-1 (ix)
   36ED 3E CC         [ 7] 1056 	ld	a, #<(_explode_ts)
   36EF DD 86 FE      [19] 1057 	add	a, -2 (ix)
   36F2 DD 77 FE      [19] 1058 	ld	-2 (ix), a
   36F5 3E 7C         [ 7] 1059 	ld	a, #>(_explode_ts)
   36F7 DD 8E FF      [19] 1060 	adc	a, -1 (ix)
   36FA DD 77 FF      [19] 1061 	ld	-1 (ix), a
   36FD DD 6E FE      [19] 1062 	ld	l,-2 (ix)
   3700 DD 66 FF      [19] 1063 	ld	h,-1 (ix)
   3703 7E            [ 7] 1064 	ld	a, (hl)
   3704 DD 77 FE      [19] 1065 	ld	-2 (ix), a
   3707 23            [ 6] 1066 	inc	hl
   3708 7E            [ 7] 1067 	ld	a, (hl)
   3709 DD 77 FF      [19] 1068 	ld	-1 (ix), a
   370C 21 03 0A      [10] 1069 	ld	hl, #0x0a03
   370F E5            [11] 1070 	push	hl
   3710 DD 6E FB      [19] 1071 	ld	l,-5 (ix)
   3713 DD 66 FC      [19] 1072 	ld	h,-4 (ix)
   3716 E5            [11] 1073 	push	hl
   3717 DD 6E FE      [19] 1074 	ld	l,-2 (ix)
   371A DD 66 FF      [19] 1075 	ld	h,-1 (ix)
   371D E5            [11] 1076 	push	hl
   371E CD B8 8E      [17] 1077 	call	_cpct_drawSpriteMasked
                           1078 ;src/lib/video.c:328: ey += SZ_GRID_PY;
   3721 DD 7E FA      [19] 1079 	ld	a, -6 (ix)
   3724 C6 0A         [ 7] 1080 	add	a, #0x0a
                           1081 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3726 DD 77 F7      [19] 1082 	ld	-9 (ix), a
   3729 F5            [11] 1083 	push	af
   372A 33            [ 6] 1084 	inc	sp
   372B DD 7E F8      [19] 1085 	ld	a, -8 (ix)
   372E F5            [11] 1086 	push	af
   372F 33            [ 6] 1087 	inc	sp
   3730 21 00 C0      [10] 1088 	ld	hl, #0xc000
   3733 E5            [11] 1089 	push	hl
   3734 CD 09 92      [17] 1090 	call	_cpct_getScreenPtr
   3737 DD 74 F6      [19] 1091 	ld	-10 (ix), h
                           1092 ;src/lib/video.c:329: e_pos = v_get_pos(ex, ey);
   373A DD 75 F5      [19] 1093 	ld	-11 (ix), l
   373D DD 75 F1      [19] 1094 	ld	-15 (ix), l
   3740 DD 7E F6      [19] 1095 	ld	a, -10 (ix)
   3743 DD 77 F2      [19] 1096 	ld	-14 (ix), a
                           1097 ;src/lib/video.c:330: cpct_drawSpriteMasked(explode_ts[g_player.explode_f], e_pos, SZ_GRID_PX,
   3746 DD 7E F1      [19] 1098 	ld	a, -15 (ix)
   3749 DD 77 FB      [19] 1099 	ld	-5 (ix), a
   374C DD 7E F2      [19] 1100 	ld	a, -14 (ix)
   374F DD 77 FC      [19] 1101 	ld	-4 (ix), a
   3752 3A F9 9F      [13] 1102 	ld	a,(#(_g_player + 0x0009) + 0)
   3755 DD 77 FE      [19] 1103 	ld	-2 (ix), a
   3758 DD 77 FE      [19] 1104 	ld	-2 (ix), a
   375B DD 36 FF 00   [19] 1105 	ld	-1 (ix), #0x00
   375F DD CB FE 26   [23] 1106 	sla	-2 (ix)
   3763 DD CB FF 16   [23] 1107 	rl	-1 (ix)
   3767 3E CC         [ 7] 1108 	ld	a, #<(_explode_ts)
   3769 DD 86 FE      [19] 1109 	add	a, -2 (ix)
   376C DD 77 FE      [19] 1110 	ld	-2 (ix), a
   376F 3E 7C         [ 7] 1111 	ld	a, #>(_explode_ts)
   3771 DD 8E FF      [19] 1112 	adc	a, -1 (ix)
   3774 DD 77 FF      [19] 1113 	ld	-1 (ix), a
   3777 DD 6E FE      [19] 1114 	ld	l,-2 (ix)
   377A DD 66 FF      [19] 1115 	ld	h,-1 (ix)
   377D 7E            [ 7] 1116 	ld	a, (hl)
   377E DD 77 FE      [19] 1117 	ld	-2 (ix), a
   3781 23            [ 6] 1118 	inc	hl
   3782 7E            [ 7] 1119 	ld	a, (hl)
   3783 DD 77 FF      [19] 1120 	ld	-1 (ix), a
   3786 21 03 0A      [10] 1121 	ld	hl, #0x0a03
   3789 E5            [11] 1122 	push	hl
   378A DD 6E FB      [19] 1123 	ld	l,-5 (ix)
   378D DD 66 FC      [19] 1124 	ld	h,-4 (ix)
   3790 E5            [11] 1125 	push	hl
   3791 DD 6E FE      [19] 1126 	ld	l,-2 (ix)
   3794 DD 66 FF      [19] 1127 	ld	h,-1 (ix)
   3797 E5            [11] 1128 	push	hl
   3798 CD B8 8E      [17] 1129 	call	_cpct_drawSpriteMasked
                           1130 ;src/lib/video.c:332: ex -= SZ_GRID_PX;
   379B DD 7E F8      [19] 1131 	ld	a, -8 (ix)
   379E C6 FD         [ 7] 1132 	add	a, #0xfd
   37A0 47            [ 4] 1133 	ld	b, a
                           1134 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   37A1 DD 7E F7      [19] 1135 	ld	a, -9 (ix)
   37A4 F5            [11] 1136 	push	af
   37A5 33            [ 6] 1137 	inc	sp
   37A6 C5            [11] 1138 	push	bc
   37A7 33            [ 6] 1139 	inc	sp
   37A8 21 00 C0      [10] 1140 	ld	hl, #0xc000
   37AB E5            [11] 1141 	push	hl
   37AC CD 09 92      [17] 1142 	call	_cpct_getScreenPtr
   37AF DD 74 F4      [19] 1143 	ld	-12 (ix), h
   37B2 DD 75 F3      [19] 1144 	ld	-13 (ix), l
   37B5 DD 75 FB      [19] 1145 	ld	-5 (ix), l
   37B8 DD 7E F4      [19] 1146 	ld	a, -12 (ix)
   37BB DD 77 FC      [19] 1147 	ld	-4 (ix), a
                           1148 ;src/lib/video.c:334: cpct_drawSpriteMasked(explode_ts[g_player.explode_f], e_pos, SZ_GRID_PX,
   37BE 3A F9 9F      [13] 1149 	ld	a,(#(_g_player + 0x0009) + 0)
   37C1 DD 77 FE      [19] 1150 	ld	-2 (ix), a
   37C4 DD 77 FE      [19] 1151 	ld	-2 (ix), a
   37C7 DD 36 FF 00   [19] 1152 	ld	-1 (ix), #0x00
   37CB DD CB FE 26   [23] 1153 	sla	-2 (ix)
   37CF DD CB FF 16   [23] 1154 	rl	-1 (ix)
   37D3 3E CC         [ 7] 1155 	ld	a, #<(_explode_ts)
   37D5 DD 86 FE      [19] 1156 	add	a, -2 (ix)
   37D8 DD 77 FE      [19] 1157 	ld	-2 (ix), a
   37DB 3E 7C         [ 7] 1158 	ld	a, #>(_explode_ts)
   37DD DD 8E FF      [19] 1159 	adc	a, -1 (ix)
   37E0 DD 77 FF      [19] 1160 	ld	-1 (ix), a
   37E3 DD 6E FE      [19] 1161 	ld	l,-2 (ix)
   37E6 DD 66 FF      [19] 1162 	ld	h,-1 (ix)
   37E9 7E            [ 7] 1163 	ld	a, (hl)
   37EA DD 77 FE      [19] 1164 	ld	-2 (ix), a
   37ED 23            [ 6] 1165 	inc	hl
   37EE 7E            [ 7] 1166 	ld	a, (hl)
   37EF DD 77 FF      [19] 1167 	ld	-1 (ix), a
   37F2 21 03 0A      [10] 1168 	ld	hl, #0x0a03
   37F5 E5            [11] 1169 	push	hl
   37F6 DD 6E FB      [19] 1170 	ld	l,-5 (ix)
   37F9 DD 66 FC      [19] 1171 	ld	h,-4 (ix)
   37FC E5            [11] 1172 	push	hl
   37FD DD 6E FE      [19] 1173 	ld	l,-2 (ix)
   3800 DD 66 FF      [19] 1174 	ld	h,-1 (ix)
   3803 E5            [11] 1175 	push	hl
   3804 CD B8 8E      [17] 1176 	call	_cpct_drawSpriteMasked
   3807                    1177 00109$:
   3807 DD F9         [10] 1178 	ld	sp, ix
   3809 DD E1         [14] 1179 	pop	ix
   380B C9            [10] 1180 	ret
   380C                    1181 _v_draw_player_spr_idx_1_330:
   380C 07                 1182 	.db #0x07	; 7
   380D 06                 1183 	.db #0x06	; 6
   380E 08                 1184 	.db #0x08	; 8
   380F 05                 1185 	.db #0x05	; 5
   3810                    1186 _v_draw_player_b_spr_idx_1_330:
   3810 03                 1187 	.db #0x03	; 3
   3811 02                 1188 	.db #0x02	; 2
   3812 04                 1189 	.db #0x04	; 4
   3813 01                 1190 	.db #0x01	; 1
                           1191 ;src/lib/video.c:339: void v_draw_enemies(void) {
                           1192 ;	---------------------------------
                           1193 ; Function v_draw_enemies
                           1194 ; ---------------------------------
   3814                    1195 _v_draw_enemies::
   3814 DD E5         [15] 1196 	push	ix
   3816 DD 21 00 00   [14] 1197 	ld	ix,#0
   381A DD 39         [15] 1198 	add	ix,sp
   381C 21 F4 FF      [10] 1199 	ld	hl, #-12
   381F 39            [11] 1200 	add	hl, sp
   3820 F9            [ 6] 1201 	ld	sp, hl
                           1202 ;src/lib/video.c:349: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   3821 DD 36 F4 00   [19] 1203 	ld	-12 (ix), #0x00
   3825                    1204 00125$:
   3825 3E 03         [ 7] 1205 	ld	a, #0x03
   3827 DD 96 F4      [19] 1206 	sub	a, -12 (ix)
   382A E2 2F 38      [10] 1207 	jp	PO, 00180$
   382D EE 80         [ 7] 1208 	xor	a, #0x80
   382F                    1209 00180$:
   382F FA 9B 3A      [10] 1210 	jp	M, 00127$
                           1211 ;src/lib/video.c:352: spr_st = g_enemies[i].fired ? spr_idx_f[i] : spr_idx[i];
   3832 DD 4E F4      [19] 1212 	ld	c, -12 (ix)
   3835 DD 7E F4      [19] 1213 	ld	a, -12 (ix)
   3838 17            [ 4] 1214 	rla
   3839 9F            [ 4] 1215 	sbc	a, a
   383A 47            [ 4] 1216 	ld	b, a
   383B 69            [ 4] 1217 	ld	l, c
   383C 60            [ 4] 1218 	ld	h, b
   383D 29            [11] 1219 	add	hl, hl
   383E 29            [11] 1220 	add	hl, hl
   383F 29            [11] 1221 	add	hl, hl
   3840 3E EB         [ 7] 1222 	ld	a, #<(_g_enemies)
   3842 85            [ 4] 1223 	add	a, l
   3843 DD 77 FE      [19] 1224 	ld	-2 (ix), a
   3846 3E 9D         [ 7] 1225 	ld	a, #>(_g_enemies)
   3848 8C            [ 4] 1226 	adc	a, h
   3849 DD 77 FF      [19] 1227 	ld	-1 (ix), a
   384C DD 6E FE      [19] 1228 	ld	l,-2 (ix)
   384F DD 66 FF      [19] 1229 	ld	h,-1 (ix)
   3852 11 07 00      [10] 1230 	ld	de, #0x0007
   3855 19            [11] 1231 	add	hl, de
   3856 CB 46         [12] 1232 	bit	0, (hl)
   3858 28 07         [12] 1233 	jr	Z,00129$
   385A 21 A4 3A      [10] 1234 	ld	hl, #_v_draw_enemies_spr_idx_f_1_349
   385D 09            [11] 1235 	add	hl, bc
   385E 4E            [ 7] 1236 	ld	c, (hl)
   385F 18 05         [12] 1237 	jr	00130$
   3861                    1238 00129$:
   3861 21 A0 3A      [10] 1239 	ld	hl, #_v_draw_enemies_spr_idx_1_349
   3864 09            [11] 1240 	add	hl, bc
   3865 4E            [ 7] 1241 	ld	c, (hl)
   3866                    1242 00130$:
   3866 DD 71 F5      [19] 1243 	ld	-11 (ix), c
                           1244 ;src/lib/video.c:355: loc = g_enemies[i].loc;
   3869 DD 6E FE      [19] 1245 	ld	l,-2 (ix)
   386C DD 66 FF      [19] 1246 	ld	h,-1 (ix)
   386F 23            [ 6] 1247 	inc	hl
   3870 4E            [ 7] 1248 	ld	c, (hl)
                           1249 ;src/lib/video.c:358: if (i % 2 == 0) {
   3871 C5            [11] 1250 	push	bc
   3872 3E 02         [ 7] 1251 	ld	a, #0x02
   3874 F5            [11] 1252 	push	af
   3875 33            [ 6] 1253 	inc	sp
   3876 DD 7E F4      [19] 1254 	ld	a, -12 (ix)
   3879 F5            [11] 1255 	push	af
   387A 33            [ 6] 1256 	inc	sp
                           1257 ;src/lib/video.c:359: px = GRID_LOC_X + ((loc - 1) * GRID_P_W);
   387B CD 31 8D      [17] 1258 	call	__moduschar
   387E F1            [10] 1259 	pop	af
   387F DD 75 FE      [19] 1260 	ld	-2 (ix), l
   3882 C1            [10] 1261 	pop	bc
   3883 06 00         [ 7] 1262 	ld	b, #0x00
   3885 79            [ 4] 1263 	ld	a, c
   3886 C6 FF         [ 7] 1264 	add	a, #0xff
   3888 DD 77 FC      [19] 1265 	ld	-4 (ix), a
   388B 78            [ 4] 1266 	ld	a, b
   388C CE FF         [ 7] 1267 	adc	a, #0xff
   388E DD 77 FD      [19] 1268 	ld	-3 (ix), a
                           1269 ;src/lib/video.c:358: if (i % 2 == 0) {
   3891 DD 7E FE      [19] 1270 	ld	a, -2 (ix)
   3894 B7            [ 4] 1271 	or	a, a
   3895 20 51         [12] 1272 	jr	NZ,00110$
                           1273 ;src/lib/video.c:359: px = GRID_LOC_X + ((loc - 1) * GRID_P_W);
   3897 DD 4E FC      [19] 1274 	ld	c,-4 (ix)
   389A DD 46 FD      [19] 1275 	ld	b,-3 (ix)
   389D 69            [ 4] 1276 	ld	l, c
   389E 60            [ 4] 1277 	ld	h, b
   389F 29            [11] 1278 	add	hl, hl
   38A0 09            [11] 1279 	add	hl, bc
   38A1 DD 75 FA      [19] 1280 	ld	-6 (ix), l
   38A4 DD 74 FB      [19] 1281 	ld	-5 (ix), h
   38A7 DD 7E FA      [19] 1282 	ld	a, -6 (ix)
   38AA C6 02         [ 7] 1283 	add	a, #0x02
   38AC DD 77 F8      [19] 1284 	ld	-8 (ix), a
   38AF DD 7E FB      [19] 1285 	ld	a, -5 (ix)
   38B2 CE 00         [ 7] 1286 	adc	a, #0x00
   38B4 DD 77 F9      [19] 1287 	ld	-7 (ix), a
                           1288 ;src/lib/video.c:360: py = i == DIR_NORTH ? GRID_LOC_Y - 8 : GRID_LOC_Y + (GRID_U_H * GRID_P_H);
   38B7 DD 7E F4      [19] 1289 	ld	a, -12 (ix)
   38BA B7            [ 4] 1290 	or	a, a
   38BB 20 04         [12] 1291 	jr	NZ,00131$
   38BD 0E 0A         [ 7] 1292 	ld	c, #0x0a
   38BF 18 02         [12] 1293 	jr	00132$
   38C1                    1294 00131$:
   38C1 0E BC         [ 7] 1295 	ld	c, #0xbc
   38C3                    1296 00132$:
   38C3 DD 71 F6      [19] 1297 	ld	-10 (ix), c
   38C6 DD 36 F7 00   [19] 1298 	ld	-9 (ix), #0x00
                           1299 ;src/lib/video.c:361: if (px < 0)
   38CA DD CB F9 7E   [20] 1300 	bit	7, -7 (ix)
   38CE 28 08         [12] 1301 	jr	Z,00102$
                           1302 ;src/lib/video.c:362: px = 0;
   38D0 DD 36 F8 00   [19] 1303 	ld	-8 (ix), #0x00
   38D4 DD 36 F9 00   [19] 1304 	ld	-7 (ix), #0x00
   38D8                    1305 00102$:
                           1306 ;src/lib/video.c:363: if (py < 0)
   38D8 DD CB F7 7E   [20] 1307 	bit	7, -9 (ix)
   38DC 28 4D         [12] 1308 	jr	Z,00111$
                           1309 ;src/lib/video.c:364: py = 0;
   38DE DD 36 F6 00   [19] 1310 	ld	-10 (ix), #0x00
   38E2 DD 36 F7 00   [19] 1311 	ld	-9 (ix), #0x00
   38E6 18 43         [12] 1312 	jr	00111$
   38E8                    1313 00110$:
                           1314 ;src/lib/video.c:366: px = i == DIR_WEST ? GRID_LOC_X - 2 : GRID_LOC_X + (GRID_U_W * GRID_P_W);
   38E8 DD 7E F4      [19] 1315 	ld	a, -12 (ix)
   38EB D6 03         [ 7] 1316 	sub	a,#0x03
   38ED 28 02         [12] 1317 	jr	Z,00134$
   38EF 3E 4D         [ 7] 1318 	ld	a, #0x4d
   38F1                    1319 00134$:
   38F1 DD 77 F8      [19] 1320 	ld	-8 (ix), a
   38F4 17            [ 4] 1321 	rla
   38F5 9F            [ 4] 1322 	sbc	a, a
   38F6 DD 77 F9      [19] 1323 	ld	-7 (ix), a
                           1324 ;src/lib/video.c:367: py = GRID_LOC_Y + ((loc - 1) * GRID_P_H);
   38F9 DD 4E FC      [19] 1325 	ld	c,-4 (ix)
   38FC DD 46 FD      [19] 1326 	ld	b,-3 (ix)
   38FF 69            [ 4] 1327 	ld	l, c
   3900 60            [ 4] 1328 	ld	h, b
   3901 29            [11] 1329 	add	hl, hl
   3902 29            [11] 1330 	add	hl, hl
   3903 09            [11] 1331 	add	hl, bc
   3904 29            [11] 1332 	add	hl, hl
   3905 01 12 00      [10] 1333 	ld	bc,#0x0012
   3908 09            [11] 1334 	add	hl,bc
   3909 DD 75 F6      [19] 1335 	ld	-10 (ix), l
   390C DD 74 F7      [19] 1336 	ld	-9 (ix), h
                           1337 ;src/lib/video.c:368: if (px < 0)
   390F DD CB F9 7E   [20] 1338 	bit	7, -7 (ix)
   3913 28 08         [12] 1339 	jr	Z,00106$
                           1340 ;src/lib/video.c:369: px = 0;
   3915 DD 36 F8 00   [19] 1341 	ld	-8 (ix), #0x00
   3919 DD 36 F9 00   [19] 1342 	ld	-7 (ix), #0x00
   391D                    1343 00106$:
                           1344 ;src/lib/video.c:370: if (py < 0)
   391D DD CB F7 7E   [20] 1345 	bit	7, -9 (ix)
   3921 28 08         [12] 1346 	jr	Z,00111$
                           1347 ;src/lib/video.c:371: py = 0;
   3923 DD 36 F6 00   [19] 1348 	ld	-10 (ix), #0x00
   3927 DD 36 F7 00   [19] 1349 	ld	-9 (ix), #0x00
   392B                    1350 00111$:
                           1351 ;src/lib/video.c:378: v_pos = v_get_pos(px - 1, py);
   392B DD 4E F6      [19] 1352 	ld	c, -10 (ix)
                           1353 ;src/lib/video.c:380: v_pos = v_get_pos(px, py);
   392E DD 46 F8      [19] 1354 	ld	b, -8 (ix)
                           1355 ;src/lib/video.c:381: cpct_drawSprite(enemies_h_ts[spr_st], v_pos, 3, 8);
   3931 DD 6E F5      [19] 1356 	ld	l, -11 (ix)
   3934 26 00         [ 7] 1357 	ld	h, #0x00
   3936 29            [11] 1358 	add	hl, hl
   3937 5D            [ 4] 1359 	ld	e, l
   3938 54            [ 4] 1360 	ld	d, h
                           1361 ;src/lib/video.c:375: if (i % 2 == 0) {
   3939 DD 7E FE      [19] 1362 	ld	a, -2 (ix)
   393C B7            [ 4] 1363 	or	a, a
   393D C2 16 3A      [10] 1364 	jp	NZ, 00113$
                           1365 ;src/lib/video.c:378: v_pos = v_get_pos(px - 1, py);
   3940 61            [ 4] 1366 	ld	h, c
   3941 DD 7E F8      [19] 1367 	ld	a, -8 (ix)
   3944 DD 77 FA      [19] 1368 	ld	-6 (ix), a
   3947 C6 FF         [ 7] 1369 	add	a, #0xff
                           1370 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3949 C5            [11] 1371 	push	bc
   394A D5            [11] 1372 	push	de
   394B E5            [11] 1373 	push	hl
   394C 33            [ 6] 1374 	inc	sp
   394D F5            [11] 1375 	push	af
   394E 33            [ 6] 1376 	inc	sp
   394F 21 00 C0      [10] 1377 	ld	hl, #0xc000
   3952 E5            [11] 1378 	push	hl
   3953 CD 09 92      [17] 1379 	call	_cpct_getScreenPtr
   3956 D1            [10] 1380 	pop	de
   3957 C1            [10] 1381 	pop	bc
                           1382 ;src/lib/video.c:379: cpct_drawSolidBox(v_pos, 0, 1, 8);
   3958 E5            [11] 1383 	push	hl
   3959 FD E1         [14] 1384 	pop	iy
   395B C5            [11] 1385 	push	bc
   395C D5            [11] 1386 	push	de
   395D 21 01 08      [10] 1387 	ld	hl, #0x0801
   3960 E5            [11] 1388 	push	hl
   3961 21 00 00      [10] 1389 	ld	hl, #0x0000
   3964 E5            [11] 1390 	push	hl
   3965 FD E5         [15] 1391 	push	iy
   3967 CD 61 91      [17] 1392 	call	_cpct_drawSolidBox
   396A D1            [10] 1393 	pop	de
   396B C1            [10] 1394 	pop	bc
                           1395 ;src/lib/video.c:380: v_pos = v_get_pos(px, py);
                           1396 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   396C C5            [11] 1397 	push	bc
   396D D5            [11] 1398 	push	de
   396E 79            [ 4] 1399 	ld	a, c
   396F F5            [11] 1400 	push	af
   3970 33            [ 6] 1401 	inc	sp
   3971 C5            [11] 1402 	push	bc
   3972 33            [ 6] 1403 	inc	sp
   3973 21 00 C0      [10] 1404 	ld	hl, #0xc000
   3976 E5            [11] 1405 	push	hl
   3977 CD 09 92      [17] 1406 	call	_cpct_getScreenPtr
   397A D1            [10] 1407 	pop	de
   397B C1            [10] 1408 	pop	bc
                           1409 ;src/lib/video.c:381: cpct_drawSprite(enemies_h_ts[spr_st], v_pos, 3, 8);
   397C E5            [11] 1410 	push	hl
   397D FD E1         [14] 1411 	pop	iy
   397F 21 1A 7E      [10] 1412 	ld	hl, #_enemies_h_ts
   3982 19            [11] 1413 	add	hl, de
   3983 5E            [ 7] 1414 	ld	e, (hl)
   3984 23            [ 6] 1415 	inc	hl
   3985 56            [ 7] 1416 	ld	d, (hl)
   3986 C5            [11] 1417 	push	bc
   3987 21 03 08      [10] 1418 	ld	hl, #0x0803
   398A E5            [11] 1419 	push	hl
   398B FD E5         [15] 1420 	push	iy
   398D D5            [11] 1421 	push	de
   398E CD 97 8D      [17] 1422 	call	_cpct_drawSprite
   3991 C1            [10] 1423 	pop	bc
                           1424 ;src/lib/video.c:382: v_pos = v_get_pos(px + 3, py);
   3992 DD 46 FA      [19] 1425 	ld	b, -6 (ix)
   3995 04            [ 4] 1426 	inc	b
   3996 04            [ 4] 1427 	inc	b
   3997 04            [ 4] 1428 	inc	b
                           1429 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3998 C5            [11] 1430 	push	bc
   3999 79            [ 4] 1431 	ld	a, c
   399A F5            [11] 1432 	push	af
   399B 33            [ 6] 1433 	inc	sp
   399C C5            [11] 1434 	push	bc
   399D 33            [ 6] 1435 	inc	sp
   399E 21 00 C0      [10] 1436 	ld	hl, #0xc000
   39A1 E5            [11] 1437 	push	hl
   39A2 CD 09 92      [17] 1438 	call	_cpct_getScreenPtr
   39A5 C1            [10] 1439 	pop	bc
                           1440 ;src/lib/video.c:383: cpct_drawSprite(enemies_h_ts[spr_st + 1], v_pos, 3, 8);
   39A6 E5            [11] 1441 	push	hl
   39A7 FD E1         [14] 1442 	pop	iy
   39A9 DD 6E F5      [19] 1443 	ld	l, -11 (ix)
   39AC 2C            [ 4] 1444 	inc	l
   39AD 26 00         [ 7] 1445 	ld	h, #0x00
   39AF 29            [11] 1446 	add	hl, hl
   39B0 11 1A 7E      [10] 1447 	ld	de, #_enemies_h_ts
   39B3 19            [11] 1448 	add	hl, de
   39B4 5E            [ 7] 1449 	ld	e, (hl)
   39B5 23            [ 6] 1450 	inc	hl
   39B6 56            [ 7] 1451 	ld	d, (hl)
   39B7 C5            [11] 1452 	push	bc
   39B8 21 03 08      [10] 1453 	ld	hl, #0x0803
   39BB E5            [11] 1454 	push	hl
   39BC FD E5         [15] 1455 	push	iy
   39BE D5            [11] 1456 	push	de
   39BF CD 97 8D      [17] 1457 	call	_cpct_drawSprite
   39C2 C1            [10] 1458 	pop	bc
                           1459 ;src/lib/video.c:384: v_pos = v_get_pos(px + 6, py);
   39C3 DD 7E FA      [19] 1460 	ld	a, -6 (ix)
   39C6 C6 06         [ 7] 1461 	add	a, #0x06
   39C8 47            [ 4] 1462 	ld	b, a
                           1463 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   39C9 C5            [11] 1464 	push	bc
   39CA 79            [ 4] 1465 	ld	a, c
   39CB F5            [11] 1466 	push	af
   39CC 33            [ 6] 1467 	inc	sp
   39CD C5            [11] 1468 	push	bc
   39CE 33            [ 6] 1469 	inc	sp
   39CF 21 00 C0      [10] 1470 	ld	hl, #0xc000
   39D2 E5            [11] 1471 	push	hl
   39D3 CD 09 92      [17] 1472 	call	_cpct_getScreenPtr
   39D6 C1            [10] 1473 	pop	bc
                           1474 ;src/lib/video.c:385: cpct_drawSprite(enemies_h_ts[spr_st + 2], v_pos, 3, 8);
   39D7 E5            [11] 1475 	push	hl
   39D8 FD E1         [14] 1476 	pop	iy
   39DA DD 6E F5      [19] 1477 	ld	l, -11 (ix)
   39DD 2C            [ 4] 1478 	inc	l
   39DE 2C            [ 4] 1479 	inc	l
   39DF 26 00         [ 7] 1480 	ld	h, #0x00
   39E1 29            [11] 1481 	add	hl, hl
   39E2 11 1A 7E      [10] 1482 	ld	de, #_enemies_h_ts
   39E5 19            [11] 1483 	add	hl, de
   39E6 5E            [ 7] 1484 	ld	e, (hl)
   39E7 23            [ 6] 1485 	inc	hl
   39E8 56            [ 7] 1486 	ld	d, (hl)
   39E9 C5            [11] 1487 	push	bc
   39EA 21 03 08      [10] 1488 	ld	hl, #0x0803
   39ED E5            [11] 1489 	push	hl
   39EE FD E5         [15] 1490 	push	iy
   39F0 D5            [11] 1491 	push	de
   39F1 CD 97 8D      [17] 1492 	call	_cpct_drawSprite
   39F4 C1            [10] 1493 	pop	bc
                           1494 ;src/lib/video.c:386: v_pos = v_get_pos(px + 9, py);
   39F5 DD 7E FA      [19] 1495 	ld	a, -6 (ix)
   39F8 C6 09         [ 7] 1496 	add	a, #0x09
   39FA 47            [ 4] 1497 	ld	b, a
                           1498 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   39FB 79            [ 4] 1499 	ld	a, c
   39FC F5            [11] 1500 	push	af
   39FD 33            [ 6] 1501 	inc	sp
   39FE C5            [11] 1502 	push	bc
   39FF 33            [ 6] 1503 	inc	sp
   3A00 21 00 C0      [10] 1504 	ld	hl, #0xc000
   3A03 E5            [11] 1505 	push	hl
   3A04 CD 09 92      [17] 1506 	call	_cpct_getScreenPtr
                           1507 ;src/lib/video.c:386: v_pos = v_get_pos(px + 9, py);
                           1508 ;src/lib/video.c:387: cpct_drawSolidBox(v_pos, 0, 1, 8);
   3A07 01 01 08      [10] 1509 	ld	bc, #0x0801
   3A0A C5            [11] 1510 	push	bc
   3A0B 01 00 00      [10] 1511 	ld	bc, #0x0000
   3A0E C5            [11] 1512 	push	bc
   3A0F E5            [11] 1513 	push	hl
   3A10 CD 61 91      [17] 1514 	call	_cpct_drawSolidBox
   3A13 C3 95 3A      [10] 1515 	jp	00126$
   3A16                    1516 00113$:
                           1517 ;src/lib/video.c:391: v_pos = v_get_pos(px, py);
   3A16 60            [ 4] 1518 	ld	h, b
                           1519 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3A17 C5            [11] 1520 	push	bc
   3A18 D5            [11] 1521 	push	de
   3A19 79            [ 4] 1522 	ld	a, c
   3A1A F5            [11] 1523 	push	af
   3A1B 33            [ 6] 1524 	inc	sp
   3A1C E5            [11] 1525 	push	hl
   3A1D 33            [ 6] 1526 	inc	sp
   3A1E 21 00 C0      [10] 1527 	ld	hl, #0xc000
   3A21 E5            [11] 1528 	push	hl
   3A22 CD 09 92      [17] 1529 	call	_cpct_getScreenPtr
   3A25 D1            [10] 1530 	pop	de
   3A26 C1            [10] 1531 	pop	bc
                           1532 ;src/lib/video.c:392: cpct_drawSprite(enemies_v_ts[spr_st], v_pos, 2, 12);
   3A27 E5            [11] 1533 	push	hl
   3A28 FD E1         [14] 1534 	pop	iy
   3A2A 21 02 7E      [10] 1535 	ld	hl, #_enemies_v_ts
   3A2D 19            [11] 1536 	add	hl, de
   3A2E 5E            [ 7] 1537 	ld	e, (hl)
   3A2F 23            [ 6] 1538 	inc	hl
   3A30 56            [ 7] 1539 	ld	d, (hl)
   3A31 C5            [11] 1540 	push	bc
   3A32 21 02 0C      [10] 1541 	ld	hl, #0x0c02
   3A35 E5            [11] 1542 	push	hl
   3A36 FD E5         [15] 1543 	push	iy
   3A38 D5            [11] 1544 	push	de
   3A39 CD 97 8D      [17] 1545 	call	_cpct_drawSprite
   3A3C C1            [10] 1546 	pop	bc
                           1547 ;src/lib/video.c:393: v_pos = v_get_pos(px, py + 12);
   3A3D DD 4E F6      [19] 1548 	ld	c, -10 (ix)
   3A40 79            [ 4] 1549 	ld	a, c
   3A41 C6 0C         [ 7] 1550 	add	a, #0x0c
   3A43 57            [ 4] 1551 	ld	d, a
                           1552 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3A44 C5            [11] 1553 	push	bc
   3A45 58            [ 4] 1554 	ld	e, b
   3A46 D5            [11] 1555 	push	de
   3A47 21 00 C0      [10] 1556 	ld	hl, #0xc000
   3A4A E5            [11] 1557 	push	hl
   3A4B CD 09 92      [17] 1558 	call	_cpct_getScreenPtr
   3A4E C1            [10] 1559 	pop	bc
                           1560 ;src/lib/video.c:394: cpct_drawSprite(enemies_v_ts[spr_st + 4], v_pos, 2, 12);
   3A4F E5            [11] 1561 	push	hl
   3A50 FD E1         [14] 1562 	pop	iy
   3A52 DD 7E F5      [19] 1563 	ld	a, -11 (ix)
   3A55 C6 04         [ 7] 1564 	add	a, #0x04
   3A57 6F            [ 4] 1565 	ld	l, a
   3A58 26 00         [ 7] 1566 	ld	h, #0x00
   3A5A 29            [11] 1567 	add	hl, hl
   3A5B 11 02 7E      [10] 1568 	ld	de, #_enemies_v_ts
   3A5E 19            [11] 1569 	add	hl, de
   3A5F 5E            [ 7] 1570 	ld	e, (hl)
   3A60 23            [ 6] 1571 	inc	hl
   3A61 56            [ 7] 1572 	ld	d, (hl)
   3A62 C5            [11] 1573 	push	bc
   3A63 21 02 0C      [10] 1574 	ld	hl, #0x0c02
   3A66 E5            [11] 1575 	push	hl
   3A67 FD E5         [15] 1576 	push	iy
   3A69 D5            [11] 1577 	push	de
   3A6A CD 97 8D      [17] 1578 	call	_cpct_drawSprite
   3A6D C1            [10] 1579 	pop	bc
                           1580 ;src/lib/video.c:395: v_pos = v_get_pos(px, py + 24);
   3A6E 79            [ 4] 1581 	ld	a, c
   3A6F C6 18         [ 7] 1582 	add	a, #0x18
   3A71 57            [ 4] 1583 	ld	d, a
                           1584 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3A72 58            [ 4] 1585 	ld	e, b
   3A73 D5            [11] 1586 	push	de
   3A74 21 00 C0      [10] 1587 	ld	hl, #0xc000
   3A77 E5            [11] 1588 	push	hl
   3A78 CD 09 92      [17] 1589 	call	_cpct_getScreenPtr
   3A7B EB            [ 4] 1590 	ex	de,hl
                           1591 ;src/lib/video.c:396: cpct_drawSprite(enemies_v_ts[spr_st + 8], v_pos, 2, 12);
   3A7C DD 7E F5      [19] 1592 	ld	a, -11 (ix)
   3A7F C6 08         [ 7] 1593 	add	a, #0x08
   3A81 6F            [ 4] 1594 	ld	l, a
   3A82 26 00         [ 7] 1595 	ld	h, #0x00
   3A84 29            [11] 1596 	add	hl, hl
   3A85 01 02 7E      [10] 1597 	ld	bc, #_enemies_v_ts
   3A88 09            [11] 1598 	add	hl, bc
   3A89 4E            [ 7] 1599 	ld	c, (hl)
   3A8A 23            [ 6] 1600 	inc	hl
   3A8B 46            [ 7] 1601 	ld	b, (hl)
   3A8C 21 02 0C      [10] 1602 	ld	hl, #0x0c02
   3A8F E5            [11] 1603 	push	hl
   3A90 D5            [11] 1604 	push	de
   3A91 C5            [11] 1605 	push	bc
   3A92 CD 97 8D      [17] 1606 	call	_cpct_drawSprite
   3A95                    1607 00126$:
                           1608 ;src/lib/video.c:349: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   3A95 DD 34 F4      [23] 1609 	inc	-12 (ix)
   3A98 C3 25 38      [10] 1610 	jp	00125$
   3A9B                    1611 00127$:
   3A9B DD F9         [10] 1612 	ld	sp, ix
   3A9D DD E1         [14] 1613 	pop	ix
   3A9F C9            [10] 1614 	ret
   3AA0                    1615 _v_draw_enemies_spr_idx_1_349:
   3AA0 00                 1616 	.db #0x00	; 0
   3AA1 02                 1617 	.db #0x02	; 2
   3AA2 06                 1618 	.db #0x06	; 6
   3AA3 00                 1619 	.db #0x00	; 0
   3AA4                    1620 _v_draw_enemies_spr_idx_f_1_349:
   3AA4 03                 1621 	.db #0x03	; 3
   3AA5 03                 1622 	.db #0x03	; 3
   3AA6 09                 1623 	.db #0x09	; 9
   3AA7 01                 1624 	.db #0x01	; 1
                           1625 ;src/lib/video.c:402: void v_draw_bolts(const bool all) {
                           1626 ;	---------------------------------
                           1627 ; Function v_draw_bolts
                           1628 ; ---------------------------------
   3AA8                    1629 _v_draw_bolts::
   3AA8 DD E5         [15] 1630 	push	ix
   3AAA DD 21 00 00   [14] 1631 	ld	ix,#0
   3AAE DD 39         [15] 1632 	add	ix,sp
   3AB0 F5            [11] 1633 	push	af
   3AB1 3B            [ 6] 1634 	dec	sp
                           1635 ;src/lib/video.c:404: if (g_bolt_count == 0)
   3AB2 3A 8E A2      [13] 1636 	ld	a,(#_g_bolt_count + 0)
   3AB5 B7            [ 4] 1637 	or	a, a
                           1638 ;src/lib/video.c:405: return;
                           1639 ;src/lib/video.c:407: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   3AB6 CA 47 3B      [10] 1640 	jp	Z,00114$
   3AB9 DD 36 FD 00   [19] 1641 	ld	-3 (ix), #0x00
   3ABD                    1642 00112$:
   3ABD 3E 03         [ 7] 1643 	ld	a, #0x03
   3ABF DD 96 FD      [19] 1644 	sub	a, -3 (ix)
   3AC2 E2 C7 3A      [10] 1645 	jp	PO, 00141$
   3AC5 EE 80         [ 7] 1646 	xor	a, #0x80
   3AC7                    1647 00141$:
   3AC7 FA 47 3B      [10] 1648 	jp	M, 00114$
                           1649 ;src/lib/video.c:408: if (all || g_bolts[i].active) {
   3ACA DD 4E FD      [19] 1650 	ld	c, -3 (ix)
   3ACD 79            [ 4] 1651 	ld	a, c
   3ACE CB 07         [ 8] 1652 	rlc	a
   3AD0 9F            [ 4] 1653 	sbc	a, a
   3AD1 47            [ 4] 1654 	ld	b, a
   3AD2 69            [ 4] 1655 	ld	l, c
   3AD3 60            [ 4] 1656 	ld	h, b
   3AD4 29            [11] 1657 	add	hl, hl
   3AD5 09            [11] 1658 	add	hl, bc
   3AD6 29            [11] 1659 	add	hl, hl
   3AD7 09            [11] 1660 	add	hl, bc
   3AD8 29            [11] 1661 	add	hl, hl
   3AD9 4D            [ 4] 1662 	ld	c, l
   3ADA 44            [ 4] 1663 	ld	b, h
   3ADB DD CB 04 46   [20] 1664 	bit	0, 4 (ix)
   3ADF 20 0C         [12] 1665 	jr	NZ,00107$
   3AE1 21 0B 9E      [10] 1666 	ld	hl, #_g_bolts
   3AE4 09            [11] 1667 	add	hl, bc
   3AE5 11 05 00      [10] 1668 	ld	de, #0x0005
   3AE8 19            [11] 1669 	add	hl, de
   3AE9 CB 46         [12] 1670 	bit	0, (hl)
   3AEB 28 54         [12] 1671 	jr	Z,00113$
   3AED                    1672 00107$:
                           1673 ;src/lib/video.c:409: if (g_bolts[i].dc) {
   3AED 21 0B 9E      [10] 1674 	ld	hl, #_g_bolts
   3AF0 09            [11] 1675 	add	hl,bc
   3AF1 4D            [ 4] 1676 	ld	c, l
   3AF2 44            [ 4] 1677 	ld	b, h
   3AF3 21 0B 00      [10] 1678 	ld	hl, #0x000b
   3AF6 09            [11] 1679 	add	hl,bc
   3AF7 EB            [ 4] 1680 	ex	de,hl
   3AF8 1A            [ 7] 1681 	ld	a, (de)
   3AF9 CB 47         [ 8] 1682 	bit	0, a
   3AFB 28 23         [12] 1683 	jr	Z,00104$
                           1684 ;src/lib/video.c:410: v_draw_grid_cell(g_bolts[i].dc_x, g_bolts[i].dc_y);
   3AFD C5            [11] 1685 	push	bc
   3AFE FD E1         [14] 1686 	pop	iy
   3B00 FD 7E 0D      [19] 1687 	ld	a, 13 (iy)
   3B03 DD 77 FF      [19] 1688 	ld	-1 (ix), a
   3B06 C5            [11] 1689 	push	bc
   3B07 FD E1         [14] 1690 	pop	iy
   3B09 FD 7E 0C      [19] 1691 	ld	a, 12 (iy)
   3B0C DD 77 FE      [19] 1692 	ld	-2 (ix), a
   3B0F C5            [11] 1693 	push	bc
   3B10 D5            [11] 1694 	push	de
   3B11 DD 66 FF      [19] 1695 	ld	h, -1 (ix)
   3B14 DD 6E FE      [19] 1696 	ld	l, -2 (ix)
   3B17 E5            [11] 1697 	push	hl
   3B18 CD 8B 40      [17] 1698 	call	_v_draw_grid_cell
   3B1B F1            [10] 1699 	pop	af
   3B1C D1            [10] 1700 	pop	de
   3B1D C1            [10] 1701 	pop	bc
                           1702 ;src/lib/video.c:411: g_bolts[i].dc = false;
   3B1E AF            [ 4] 1703 	xor	a, a
   3B1F 12            [ 7] 1704 	ld	(de), a
   3B20                    1705 00104$:
                           1706 ;src/lib/video.c:413: if (g_bolts[i].dp) {
   3B20 21 08 00      [10] 1707 	ld	hl, #0x0008
   3B23 09            [11] 1708 	add	hl,bc
   3B24 EB            [ 4] 1709 	ex	de,hl
   3B25 1A            [ 7] 1710 	ld	a, (de)
   3B26 CB 47         [ 8] 1711 	bit	0, a
   3B28 28 17         [12] 1712 	jr	Z,00113$
                           1713 ;src/lib/video.c:414: v_draw_grid_cell(g_bolts[i].dp_x, g_bolts[i].dp_y);
   3B2A C5            [11] 1714 	push	bc
   3B2B FD E1         [14] 1715 	pop	iy
   3B2D FD 7E 0A      [19] 1716 	ld	a, 10 (iy)
   3B30 69            [ 4] 1717 	ld	l, c
   3B31 60            [ 4] 1718 	ld	h, b
   3B32 01 09 00      [10] 1719 	ld	bc, #0x0009
   3B35 09            [11] 1720 	add	hl, bc
   3B36 4E            [ 7] 1721 	ld	c, (hl)
   3B37 D5            [11] 1722 	push	de
   3B38 47            [ 4] 1723 	ld	b, a
   3B39 C5            [11] 1724 	push	bc
   3B3A CD 8B 40      [17] 1725 	call	_v_draw_grid_cell
   3B3D F1            [10] 1726 	pop	af
   3B3E D1            [10] 1727 	pop	de
                           1728 ;src/lib/video.c:415: g_bolts[i].dp = false;
   3B3F AF            [ 4] 1729 	xor	a, a
   3B40 12            [ 7] 1730 	ld	(de), a
   3B41                    1731 00113$:
                           1732 ;src/lib/video.c:407: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   3B41 DD 34 FD      [23] 1733 	inc	-3 (ix)
   3B44 C3 BD 3A      [10] 1734 	jp	00112$
   3B47                    1735 00114$:
   3B47 DD F9         [10] 1736 	ld	sp, ix
   3B49 DD E1         [14] 1737 	pop	ix
   3B4B C9            [10] 1738 	ret
                           1739 ;src/lib/video.c:422: void v_draw_box(const dim_t *sz) {
                           1740 ;	---------------------------------
                           1741 ; Function v_draw_box
                           1742 ; ---------------------------------
   3B4C                    1743 _v_draw_box::
   3B4C DD E5         [15] 1744 	push	ix
   3B4E DD 21 00 00   [14] 1745 	ld	ix,#0
   3B52 DD 39         [15] 1746 	add	ix,sp
   3B54 21 F4 FF      [10] 1747 	ld	hl, #-12
   3B57 39            [11] 1748 	add	hl, sp
   3B58 F9            [ 6] 1749 	ld	sp, hl
                           1750 ;src/lib/video.c:427: pw = sz->w * GRID_P_W;
   3B59 DD 7E 04      [19] 1751 	ld	a, 4 (ix)
   3B5C DD 77 F9      [19] 1752 	ld	-7 (ix), a
   3B5F DD 7E 05      [19] 1753 	ld	a, 5 (ix)
   3B62 DD 77 FA      [19] 1754 	ld	-6 (ix), a
   3B65 DD 6E F9      [19] 1755 	ld	l,-7 (ix)
   3B68 DD 66 FA      [19] 1756 	ld	h,-6 (ix)
   3B6B 4E            [ 7] 1757 	ld	c, (hl)
   3B6C 79            [ 4] 1758 	ld	a, c
   3B6D 87            [ 4] 1759 	add	a, a
   3B6E 81            [ 4] 1760 	add	a, c
   3B6F 5F            [ 4] 1761 	ld	e, a
                           1762 ;src/lib/video.c:428: ph = sz->h * GRID_P_H;
   3B70 DD 7E F9      [19] 1763 	ld	a, -7 (ix)
   3B73 C6 01         [ 7] 1764 	add	a, #0x01
   3B75 DD 77 FE      [19] 1765 	ld	-2 (ix), a
   3B78 DD 7E FA      [19] 1766 	ld	a, -6 (ix)
   3B7B CE 00         [ 7] 1767 	adc	a, #0x00
   3B7D DD 77 FF      [19] 1768 	ld	-1 (ix), a
   3B80 DD 6E FE      [19] 1769 	ld	l,-2 (ix)
   3B83 DD 66 FF      [19] 1770 	ld	h,-1 (ix)
   3B86 4E            [ 7] 1771 	ld	c, (hl)
   3B87 79            [ 4] 1772 	ld	a, c
   3B88 87            [ 4] 1773 	add	a, a
   3B89 87            [ 4] 1774 	add	a, a
   3B8A 81            [ 4] 1775 	add	a, c
   3B8B 87            [ 4] 1776 	add	a, a
   3B8C DD 77 F8      [19] 1777 	ld	-8 (ix), a
                           1778 ;src/lib/video.c:431: x = 80 - (pw + (2 * GRID_P_W));
   3B8F 7B            [ 4] 1779 	ld	a, e
   3B90 C6 06         [ 7] 1780 	add	a, #0x06
   3B92 4F            [ 4] 1781 	ld	c, a
   3B93 3E 50         [ 7] 1782 	ld	a, #0x50
   3B95 91            [ 4] 1783 	sub	a, c
   3B96 47            [ 4] 1784 	ld	b, a
                           1785 ;src/lib/video.c:432: y = 200 - (ph + (2 * GRID_P_H));
   3B97 DD 7E F8      [19] 1786 	ld	a, -8 (ix)
   3B9A C6 14         [ 7] 1787 	add	a, #0x14
   3B9C 4F            [ 4] 1788 	ld	c, a
   3B9D 3E C8         [ 7] 1789 	ld	a, #0xc8
   3B9F 91            [ 4] 1790 	sub	a, c
   3BA0 4F            [ 4] 1791 	ld	c, a
                           1792 ;src/lib/video.c:433: x = x / 2;
   3BA1 78            [ 4] 1793 	ld	a, b
   3BA2 CB 3F         [ 8] 1794 	srl	a
   3BA4 DD 77 F7      [19] 1795 	ld	-9 (ix), a
                           1796 ;src/lib/video.c:434: y = y / 2;
   3BA7 79            [ 4] 1797 	ld	a, c
   3BA8 CB 3F         [ 8] 1798 	srl	a
                           1799 ;src/lib/video.c:435: v_pos = v_get_pos(x + 1, y + 2);
   3BAA DD 77 F6      [19] 1800 	ld	-10 (ix), a
   3BAD 57            [ 4] 1801 	ld	d, a
   3BAE 14            [ 4] 1802 	inc	d
   3BAF 14            [ 4] 1803 	inc	d
   3BB0 DD 46 F7      [19] 1804 	ld	b, -9 (ix)
   3BB3 04            [ 4] 1805 	inc	b
                           1806 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3BB4 D5            [11] 1807 	push	de
   3BB5 58            [ 4] 1808 	ld	e, b
   3BB6 D5            [11] 1809 	push	de
   3BB7 21 00 C0      [10] 1810 	ld	hl, #0xc000
   3BBA E5            [11] 1811 	push	hl
   3BBB CD 09 92      [17] 1812 	call	_cpct_getScreenPtr
   3BBE 4D            [ 4] 1813 	ld	c, l
   3BBF 44            [ 4] 1814 	ld	b, h
   3BC0 D1            [10] 1815 	pop	de
                           1816 ;src/lib/video.c:438: cpct_drawSolidBox(v_pos, 0, pw + 4, ph + 4);
   3BC1 DD 56 F8      [19] 1817 	ld	d, -8 (ix)
   3BC4 14            [ 4] 1818 	inc	d
   3BC5 14            [ 4] 1819 	inc	d
   3BC6 14            [ 4] 1820 	inc	d
   3BC7 14            [ 4] 1821 	inc	d
   3BC8 7B            [ 4] 1822 	ld	a, e
   3BC9 C6 04         [ 7] 1823 	add	a, #0x04
   3BCB 5F            [ 4] 1824 	ld	e, a
   3BCC D5            [11] 1825 	push	de
   3BCD 21 00 00      [10] 1826 	ld	hl, #0x0000
   3BD0 E5            [11] 1827 	push	hl
   3BD1 C5            [11] 1828 	push	bc
   3BD2 CD 61 91      [17] 1829 	call	_cpct_drawSolidBox
                           1830 ;src/lib/video.c:442: gy = y;
   3BD5 DD 46 F6      [19] 1831 	ld	b, -10 (ix)
                           1832 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3BD8 C5            [11] 1833 	push	bc
   3BD9 DD 66 F6      [19] 1834 	ld	h, -10 (ix)
   3BDC DD 6E F7      [19] 1835 	ld	l, -9 (ix)
   3BDF E5            [11] 1836 	push	hl
   3BE0 21 00 C0      [10] 1837 	ld	hl, #0xc000
   3BE3 E5            [11] 1838 	push	hl
   3BE4 CD 09 92      [17] 1839 	call	_cpct_getScreenPtr
   3BE7 EB            [ 4] 1840 	ex	de,hl
   3BE8 C1            [10] 1841 	pop	bc
                           1842 ;src/lib/video.c:444: cpct_drawSpriteMasked(gui_ts[GUI_NORTH_WEST], v_pos, GRID_P_W, GRID_P_H);
   3BE9 2A A0 7A      [16] 1843 	ld	hl, (#_gui_ts + 2)
   3BEC E5            [11] 1844 	push	hl
   3BED FD E1         [14] 1845 	pop	iy
   3BEF C5            [11] 1846 	push	bc
   3BF0 21 03 0A      [10] 1847 	ld	hl, #0x0a03
   3BF3 E5            [11] 1848 	push	hl
   3BF4 D5            [11] 1849 	push	de
   3BF5 FD E5         [15] 1850 	push	iy
   3BF7 CD B8 8E      [17] 1851 	call	_cpct_drawSpriteMasked
   3BFA C1            [10] 1852 	pop	bc
                           1853 ;src/lib/video.c:445: gx += GRID_P_W;
   3BFB DD 7E F7      [19] 1854 	ld	a, -9 (ix)
   3BFE C6 03         [ 7] 1855 	add	a, #0x03
   3C00 DD 77 FB      [19] 1856 	ld	-5 (ix), a
   3C03 4F            [ 4] 1857 	ld	c, a
                           1858 ;src/lib/video.c:446: for (u8 i = 0; i < sz->w; i++) {
   3C04 DD 36 F4 00   [19] 1859 	ld	-12 (ix), #0x00
   3C08                    1860 00115$:
   3C08 DD 6E F9      [19] 1861 	ld	l,-7 (ix)
   3C0B DD 66 FA      [19] 1862 	ld	h,-6 (ix)
   3C0E DD 7E F4      [19] 1863 	ld	a,-12 (ix)
   3C11 96            [ 7] 1864 	sub	a,(hl)
   3C12 30 24         [12] 1865 	jr	NC,00101$
                           1866 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3C14 C5            [11] 1867 	push	bc
   3C15 C5            [11] 1868 	push	bc
   3C16 21 00 C0      [10] 1869 	ld	hl, #0xc000
   3C19 E5            [11] 1870 	push	hl
   3C1A CD 09 92      [17] 1871 	call	_cpct_getScreenPtr
   3C1D C1            [10] 1872 	pop	bc
                           1873 ;src/lib/video.c:448: cpct_drawSpriteMasked(gui_ts[GUI_NORTH], v_pos, GRID_P_W, GRID_P_H);
   3C1E E5            [11] 1874 	push	hl
   3C1F FD E1         [14] 1875 	pop	iy
   3C21 2A A2 7A      [16] 1876 	ld	hl, (#_gui_ts + 4)
   3C24 C5            [11] 1877 	push	bc
   3C25 11 03 0A      [10] 1878 	ld	de, #0x0a03
   3C28 D5            [11] 1879 	push	de
   3C29 FD E5         [15] 1880 	push	iy
   3C2B E5            [11] 1881 	push	hl
   3C2C CD B8 8E      [17] 1882 	call	_cpct_drawSpriteMasked
   3C2F C1            [10] 1883 	pop	bc
                           1884 ;src/lib/video.c:449: gx += GRID_P_W;
   3C30 0C            [ 4] 1885 	inc	c
   3C31 0C            [ 4] 1886 	inc	c
   3C32 0C            [ 4] 1887 	inc	c
                           1888 ;src/lib/video.c:446: for (u8 i = 0; i < sz->w; i++) {
   3C33 DD 34 F4      [23] 1889 	inc	-12 (ix)
   3C36 18 D0         [12] 1890 	jr	00115$
   3C38                    1891 00101$:
                           1892 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3C38 C5            [11] 1893 	push	bc
   3C39 C5            [11] 1894 	push	bc
   3C3A 21 00 C0      [10] 1895 	ld	hl, #0xc000
   3C3D E5            [11] 1896 	push	hl
   3C3E CD 09 92      [17] 1897 	call	_cpct_getScreenPtr
   3C41 C1            [10] 1898 	pop	bc
                           1899 ;src/lib/video.c:452: cpct_drawSpriteMasked(gui_ts[GUI_NORTH_EAST], v_pos, GRID_P_W, GRID_P_H);
   3C42 E5            [11] 1900 	push	hl
   3C43 FD E1         [14] 1901 	pop	iy
   3C45 2A A4 7A      [16] 1902 	ld	hl, (#_gui_ts + 6)
   3C48 C5            [11] 1903 	push	bc
   3C49 11 03 0A      [10] 1904 	ld	de, #0x0a03
   3C4C D5            [11] 1905 	push	de
   3C4D FD E5         [15] 1906 	push	iy
   3C4F E5            [11] 1907 	push	hl
   3C50 CD B8 8E      [17] 1908 	call	_cpct_drawSpriteMasked
   3C53 C1            [10] 1909 	pop	bc
                           1910 ;src/lib/video.c:453: r = gx;
                           1911 ;src/lib/video.c:457: gy = y + ph;
   3C54 DD 7E F6      [19] 1912 	ld	a, -10 (ix)
   3C57 DD 86 F8      [19] 1913 	add	a, -8 (ix)
   3C5A 5F            [ 4] 1914 	ld	e, a
                           1915 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3C5B C5            [11] 1916 	push	bc
   3C5C D5            [11] 1917 	push	de
   3C5D 53            [ 4] 1918 	ld	d, e
   3C5E DD 5E F7      [19] 1919 	ld	e, -9 (ix)
   3C61 D5            [11] 1920 	push	de
   3C62 21 00 C0      [10] 1921 	ld	hl, #0xc000
   3C65 E5            [11] 1922 	push	hl
   3C66 CD 09 92      [17] 1923 	call	_cpct_getScreenPtr
   3C69 D1            [10] 1924 	pop	de
   3C6A C1            [10] 1925 	pop	bc
                           1926 ;src/lib/video.c:458: v_pos = v_get_pos(gx, gy);
   3C6B 45            [ 4] 1927 	ld	b, l
   3C6C 54            [ 4] 1928 	ld	d, h
                           1929 ;src/lib/video.c:459: cpct_drawSpriteMasked(gui_ts[GUI_SOUTH_WEST], v_pos, GRID_P_W, GRID_P_H);
   3C6D 2A AA 7A      [16] 1930 	ld	hl, (#_gui_ts + 12)
   3C70 E5            [11] 1931 	push	hl
   3C71 FD E1         [14] 1932 	pop	iy
   3C73 C5            [11] 1933 	push	bc
   3C74 D5            [11] 1934 	push	de
   3C75 21 03 0A      [10] 1935 	ld	hl, #0x0a03
   3C78 E5            [11] 1936 	push	hl
   3C79 58            [ 4] 1937 	ld	e,b
   3C7A D5            [11] 1938 	push	de
   3C7B FD E5         [15] 1939 	push	iy
   3C7D CD B8 8E      [17] 1940 	call	_cpct_drawSpriteMasked
   3C80 D1            [10] 1941 	pop	de
   3C81 C1            [10] 1942 	pop	bc
                           1943 ;src/lib/video.c:460: gx += GRID_P_W;
   3C82 DD 56 FB      [19] 1944 	ld	d, -5 (ix)
                           1945 ;src/lib/video.c:461: for (u8 i = 0; i < sz->w; i++) {
   3C85 DD 36 F4 00   [19] 1946 	ld	-12 (ix), #0x00
   3C89                    1947 00118$:
   3C89 DD 6E F9      [19] 1948 	ld	l,-7 (ix)
   3C8C DD 66 FA      [19] 1949 	ld	h,-6 (ix)
   3C8F 46            [ 7] 1950 	ld	b, (hl)
   3C90 DD 7E F4      [19] 1951 	ld	a, -12 (ix)
   3C93 90            [ 4] 1952 	sub	a, b
   3C94 30 38         [12] 1953 	jr	NC,00102$
                           1954 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3C96 C5            [11] 1955 	push	bc
   3C97 D5            [11] 1956 	push	de
   3C98 7B            [ 4] 1957 	ld	a, e
   3C99 F5            [11] 1958 	push	af
   3C9A 33            [ 6] 1959 	inc	sp
   3C9B D5            [11] 1960 	push	de
   3C9C 33            [ 6] 1961 	inc	sp
   3C9D 21 00 C0      [10] 1962 	ld	hl, #0xc000
   3CA0 E5            [11] 1963 	push	hl
   3CA1 CD 09 92      [17] 1964 	call	_cpct_getScreenPtr
   3CA4 D1            [10] 1965 	pop	de
   3CA5 C1            [10] 1966 	pop	bc
                           1967 ;src/lib/video.c:463: cpct_drawSpriteMasked(gui_ts[GUI_SOUTH], v_pos, GRID_P_W, GRID_P_H);
   3CA6 E5            [11] 1968 	push	hl
   3CA7 FD E1         [14] 1969 	pop	iy
   3CA9 2A AC 7A      [16] 1970 	ld	hl, (#_gui_ts + 14)
   3CAC DD 75 FC      [19] 1971 	ld	-4 (ix), l
   3CAF DD 74 FD      [19] 1972 	ld	-3 (ix), h
   3CB2 C5            [11] 1973 	push	bc
   3CB3 D5            [11] 1974 	push	de
   3CB4 21 03 0A      [10] 1975 	ld	hl, #0x0a03
   3CB7 E5            [11] 1976 	push	hl
   3CB8 FD E5         [15] 1977 	push	iy
   3CBA DD 6E FC      [19] 1978 	ld	l,-4 (ix)
   3CBD DD 66 FD      [19] 1979 	ld	h,-3 (ix)
   3CC0 E5            [11] 1980 	push	hl
   3CC1 CD B8 8E      [17] 1981 	call	_cpct_drawSpriteMasked
   3CC4 D1            [10] 1982 	pop	de
   3CC5 C1            [10] 1983 	pop	bc
                           1984 ;src/lib/video.c:464: gx += GRID_P_W;
   3CC6 14            [ 4] 1985 	inc	d
   3CC7 14            [ 4] 1986 	inc	d
   3CC8 14            [ 4] 1987 	inc	d
                           1988 ;src/lib/video.c:461: for (u8 i = 0; i < sz->w; i++) {
   3CC9 DD 34 F4      [23] 1989 	inc	-12 (ix)
   3CCC 18 BB         [12] 1990 	jr	00118$
   3CCE                    1991 00102$:
                           1992 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3CCE C5            [11] 1993 	push	bc
   3CCF 7B            [ 4] 1994 	ld	a, e
   3CD0 F5            [11] 1995 	push	af
   3CD1 33            [ 6] 1996 	inc	sp
   3CD2 D5            [11] 1997 	push	de
   3CD3 33            [ 6] 1998 	inc	sp
   3CD4 21 00 C0      [10] 1999 	ld	hl, #0xc000
   3CD7 E5            [11] 2000 	push	hl
   3CD8 CD 09 92      [17] 2001 	call	_cpct_getScreenPtr
   3CDB C1            [10] 2002 	pop	bc
                           2003 ;src/lib/video.c:467: cpct_drawSpriteMasked(gui_ts[GUI_SOUTH_EAST], v_pos, GRID_P_W, GRID_P_H);
   3CDC E5            [11] 2004 	push	hl
   3CDD FD E1         [14] 2005 	pop	iy
   3CDF 2A AE 7A      [16] 2006 	ld	hl, (#_gui_ts + 16)
   3CE2 C5            [11] 2007 	push	bc
   3CE3 11 03 0A      [10] 2008 	ld	de, #0x0a03
   3CE6 D5            [11] 2009 	push	de
   3CE7 FD E5         [15] 2010 	push	iy
   3CE9 E5            [11] 2011 	push	hl
   3CEA CD B8 8E      [17] 2012 	call	_cpct_drawSpriteMasked
   3CED C1            [10] 2013 	pop	bc
                           2014 ;src/lib/video.c:470: gx = x;
   3CEE DD 7E F7      [19] 2015 	ld	a, -9 (ix)
   3CF1 DD 77 F5      [19] 2016 	ld	-11 (ix), a
                           2017 ;src/lib/video.c:471: gy = y + GRID_P_H;
   3CF4 DD 7E F6      [19] 2018 	ld	a, -10 (ix)
   3CF7 C6 0A         [ 7] 2019 	add	a, #0x0a
   3CF9 5F            [ 4] 2020 	ld	e, a
   3CFA DD 73 FC      [19] 2021 	ld	-4 (ix), e
                           2022 ;src/lib/video.c:472: for (u8 i = 1; i < sz->h; i++) {
   3CFD DD 36 F4 01   [19] 2023 	ld	-12 (ix), #0x01
   3D01                    2024 00121$:
   3D01 DD 6E FE      [19] 2025 	ld	l,-2 (ix)
   3D04 DD 66 FF      [19] 2026 	ld	h,-1 (ix)
   3D07 46            [ 7] 2027 	ld	b, (hl)
   3D08 DD 7E F4      [19] 2028 	ld	a, -12 (ix)
   3D0B 90            [ 4] 2029 	sub	a, b
   3D0C 30 36         [12] 2030 	jr	NC,00103$
                           2031 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3D0E C5            [11] 2032 	push	bc
   3D0F D5            [11] 2033 	push	de
   3D10 DD 66 FC      [19] 2034 	ld	h, -4 (ix)
   3D13 DD 6E F5      [19] 2035 	ld	l, -11 (ix)
   3D16 E5            [11] 2036 	push	hl
   3D17 21 00 C0      [10] 2037 	ld	hl, #0xc000
   3D1A E5            [11] 2038 	push	hl
   3D1B CD 09 92      [17] 2039 	call	_cpct_getScreenPtr
   3D1E D1            [10] 2040 	pop	de
   3D1F C1            [10] 2041 	pop	bc
                           2042 ;src/lib/video.c:474: cpct_drawSpriteMasked(gui_ts[GUI_WEST], v_pos, GRID_P_W, GRID_P_H);
   3D20 E5            [11] 2043 	push	hl
   3D21 FD E1         [14] 2044 	pop	iy
   3D23 2A A6 7A      [16] 2045 	ld	hl, (#_gui_ts + 8)
   3D26 45            [ 4] 2046 	ld	b, l
   3D27 54            [ 4] 2047 	ld	d, h
   3D28 C5            [11] 2048 	push	bc
   3D29 D5            [11] 2049 	push	de
   3D2A 21 03 0A      [10] 2050 	ld	hl, #0x0a03
   3D2D E5            [11] 2051 	push	hl
   3D2E FD E5         [15] 2052 	push	iy
   3D30 58            [ 4] 2053 	ld	e,b
   3D31 D5            [11] 2054 	push	de
   3D32 CD B8 8E      [17] 2055 	call	_cpct_drawSpriteMasked
   3D35 D1            [10] 2056 	pop	de
   3D36 C1            [10] 2057 	pop	bc
                           2058 ;src/lib/video.c:475: gy += GRID_P_H;
   3D37 DD 7E FC      [19] 2059 	ld	a, -4 (ix)
   3D3A C6 0A         [ 7] 2060 	add	a, #0x0a
   3D3C DD 77 FC      [19] 2061 	ld	-4 (ix), a
                           2062 ;src/lib/video.c:472: for (u8 i = 1; i < sz->h; i++) {
   3D3F DD 34 F4      [23] 2063 	inc	-12 (ix)
   3D42 18 BD         [12] 2064 	jr	00121$
   3D44                    2065 00103$:
                           2066 ;src/lib/video.c:479: gx = r;
   3D44 DD 71 FC      [19] 2067 	ld	-4 (ix), c
                           2068 ;src/lib/video.c:480: gy = y + GRID_P_H;
                           2069 ;src/lib/video.c:481: for (u8 i = 1; i < sz->h; i++) {
   3D47 DD 36 F4 01   [19] 2070 	ld	-12 (ix), #0x01
   3D4B                    2071 00124$:
   3D4B DD 6E FE      [19] 2072 	ld	l,-2 (ix)
   3D4E DD 66 FF      [19] 2073 	ld	h,-1 (ix)
   3D51 DD 7E F4      [19] 2074 	ld	a,-12 (ix)
   3D54 96            [ 7] 2075 	sub	a,(hl)
   3D55 30 2B         [12] 2076 	jr	NC,00126$
                           2077 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3D57 D5            [11] 2078 	push	de
   3D58 53            [ 4] 2079 	ld	d, e
   3D59 DD 5E FC      [19] 2080 	ld	e, -4 (ix)
   3D5C D5            [11] 2081 	push	de
   3D5D 21 00 C0      [10] 2082 	ld	hl, #0xc000
   3D60 E5            [11] 2083 	push	hl
   3D61 CD 09 92      [17] 2084 	call	_cpct_getScreenPtr
   3D64 4D            [ 4] 2085 	ld	c, l
   3D65 44            [ 4] 2086 	ld	b, h
   3D66 D1            [10] 2087 	pop	de
                           2088 ;src/lib/video.c:483: cpct_drawSpriteMasked(gui_ts[GUI_EAST], v_pos, GRID_P_W, GRID_P_H);
   3D67 2A A8 7A      [16] 2089 	ld	hl, (#_gui_ts + 10)
   3D6A E5            [11] 2090 	push	hl
   3D6B FD E1         [14] 2091 	pop	iy
   3D6D D5            [11] 2092 	push	de
   3D6E 21 03 0A      [10] 2093 	ld	hl, #0x0a03
   3D71 E5            [11] 2094 	push	hl
   3D72 C5            [11] 2095 	push	bc
   3D73 FD E5         [15] 2096 	push	iy
   3D75 CD B8 8E      [17] 2097 	call	_cpct_drawSpriteMasked
   3D78 D1            [10] 2098 	pop	de
                           2099 ;src/lib/video.c:484: gy += GRID_P_H;
   3D79 7B            [ 4] 2100 	ld	a, e
   3D7A C6 0A         [ 7] 2101 	add	a, #0x0a
   3D7C 5F            [ 4] 2102 	ld	e, a
                           2103 ;src/lib/video.c:481: for (u8 i = 1; i < sz->h; i++) {
   3D7D DD 34 F4      [23] 2104 	inc	-12 (ix)
   3D80 18 C9         [12] 2105 	jr	00124$
   3D82                    2106 00126$:
   3D82 DD F9         [10] 2107 	ld	sp, ix
   3D84 DD E1         [14] 2108 	pop	ix
   3D86 C9            [10] 2109 	ret
                           2110 ;src/lib/video.c:489: void v_init_sprites(const u8 level) {
                           2111 ;	---------------------------------
                           2112 ; Function v_init_sprites
                           2113 ; ---------------------------------
   3D87                    2114 _v_init_sprites::
   3D87 DD E5         [15] 2115 	push	ix
   3D89 DD 21 00 00   [14] 2116 	ld	ix,#0
   3D8D DD 39         [15] 2117 	add	ix,sp
                           2118 ;src/lib/video.c:491: for (u8 i = CELL_G; i <= CELL_G_P_V_H; i++) {
   3D8F 0E 00         [ 7] 2119 	ld	c, #0x00
   3D91                    2120 00103$:
   3D91 3E 07         [ 7] 2121 	ld	a, #0x07
   3D93 91            [ 4] 2122 	sub	a, c
   3D94 38 3E         [12] 2123 	jr	C,00105$
                           2124 ;src/lib/video.c:492: cpct_memset(v_cells[i], 0, sizeof(v_cells[i]));
   3D96 69            [ 4] 2125 	ld	l, c
   3D97 26 00         [ 7] 2126 	ld	h, #0x00
   3D99 29            [11] 2127 	add	hl, hl
   3D9A 11 18 32      [10] 2128 	ld	de, #_v_cells
   3D9D 19            [11] 2129 	add	hl, de
   3D9E 5D            [ 4] 2130 	ld	e,l
   3D9F 54            [ 4] 2131 	ld	d,h
   3DA0 7E            [ 7] 2132 	ld	a, (hl)
   3DA1 23            [ 6] 2133 	inc	hl
   3DA2 66            [ 7] 2134 	ld	h, (hl)
   3DA3 6F            [ 4] 2135 	ld	l, a
   3DA4 E5            [11] 2136 	push	hl
   3DA5 FD E1         [14] 2137 	pop	iy
   3DA7 C5            [11] 2138 	push	bc
   3DA8 D5            [11] 2139 	push	de
   3DA9 21 02 00      [10] 2140 	ld	hl, #0x0002
   3DAC E5            [11] 2141 	push	hl
   3DAD AF            [ 4] 2142 	xor	a, a
   3DAE F5            [11] 2143 	push	af
   3DAF 33            [ 6] 2144 	inc	sp
   3DB0 FD E5         [15] 2145 	push	iy
   3DB2 CD 2E 91      [17] 2146 	call	_cpct_memset
   3DB5 D1            [10] 2147 	pop	de
   3DB6 C1            [10] 2148 	pop	bc
                           2149 ;src/lib/video.c:493: v_generate_sprite(v_cells[i], v_spr_map[i], level);
   3DB7 21 28 32      [10] 2150 	ld	hl, #_v_spr_map
   3DBA 06 00         [ 7] 2151 	ld	b, #0x00
   3DBC 09            [11] 2152 	add	hl, bc
   3DBD 46            [ 7] 2153 	ld	b, (hl)
   3DBE EB            [ 4] 2154 	ex	de,hl
   3DBF 5E            [ 7] 2155 	ld	e, (hl)
   3DC0 23            [ 6] 2156 	inc	hl
   3DC1 56            [ 7] 2157 	ld	d, (hl)
   3DC2 C5            [11] 2158 	push	bc
   3DC3 DD 7E 04      [19] 2159 	ld	a, 4 (ix)
   3DC6 F5            [11] 2160 	push	af
   3DC7 33            [ 6] 2161 	inc	sp
   3DC8 C5            [11] 2162 	push	bc
   3DC9 33            [ 6] 2163 	inc	sp
   3DCA D5            [11] 2164 	push	de
   3DCB CD D5 3F      [17] 2165 	call	_v_generate_sprite
   3DCE F1            [10] 2166 	pop	af
   3DCF F1            [10] 2167 	pop	af
   3DD0 C1            [10] 2168 	pop	bc
                           2169 ;src/lib/video.c:491: for (u8 i = CELL_G; i <= CELL_G_P_V_H; i++) {
   3DD1 0C            [ 4] 2170 	inc	c
   3DD2 18 BD         [12] 2171 	jr	00103$
   3DD4                    2172 00105$:
   3DD4 DD E1         [14] 2173 	pop	ix
   3DD6 C9            [10] 2174 	ret
                           2175 ;src/lib/video.c:498: inline u8 *v_get_sprite_p(const u8 value) {
                           2176 ;	---------------------------------
                           2177 ; Function v_get_sprite_p
                           2178 ; ---------------------------------
   3DD7                    2179 _v_get_sprite_p::
   3DD7 DD E5         [15] 2180 	push	ix
   3DD9 DD 21 00 00   [14] 2181 	ld	ix,#0
   3DDD DD 39         [15] 2182 	add	ix,sp
                           2183 ;src/lib/video.c:500: switch (value) {
   3DDF DD 7E 04      [19] 2184 	ld	a, 4 (ix)
   3DE2 3D            [ 4] 2185 	dec	a
   3DE3 28 33         [12] 2186 	jr	Z,00101$
   3DE5 DD 7E 04      [19] 2187 	ld	a, 4 (ix)
   3DE8 D6 03         [ 7] 2188 	sub	a, #0x03
   3DEA 28 31         [12] 2189 	jr	Z,00102$
   3DEC DD 7E 04      [19] 2190 	ld	a, 4 (ix)
   3DEF D6 05         [ 7] 2191 	sub	a, #0x05
   3DF1 28 2F         [12] 2192 	jr	Z,00103$
   3DF3 DD 7E 04      [19] 2193 	ld	a, 4 (ix)
   3DF6 D6 07         [ 7] 2194 	sub	a, #0x07
   3DF8 28 37         [12] 2195 	jr	Z,00106$
   3DFA DD 7E 04      [19] 2196 	ld	a, 4 (ix)
   3DFD D6 09         [ 7] 2197 	sub	a, #0x09
   3DFF 28 26         [12] 2198 	jr	Z,00104$
   3E01 DD 7E 04      [19] 2199 	ld	a, 4 (ix)
   3E04 D6 0B         [ 7] 2200 	sub	a, #0x0b
   3E06 28 2E         [12] 2201 	jr	Z,00107$
   3E08 DD 7E 04      [19] 2202 	ld	a, 4 (ix)
   3E0B D6 0D         [ 7] 2203 	sub	a, #0x0d
   3E0D 28 1D         [12] 2204 	jr	Z,00105$
   3E0F DD 7E 04      [19] 2205 	ld	a, 4 (ix)
   3E12 D6 0F         [ 7] 2206 	sub	a, #0x0f
   3E14 28 25         [12] 2207 	jr	Z,00108$
   3E16 18 28         [12] 2208 	jr	00109$
                           2209 ;src/lib/video.c:501: case FLAG_GRID:
   3E18                    2210 00101$:
                           2211 ;src/lib/video.c:502: return v_cells[CELL_G];
   3E18 2A 18 32      [16] 2212 	ld	hl, (#_v_cells + 0)
   3E1B 18 26         [12] 2213 	jr	00111$
                           2214 ;src/lib/video.c:504: case FLAG_GRID | FLAG_POD:
   3E1D                    2215 00102$:
                           2216 ;src/lib/video.c:505: return v_cells[CELL_G_P];
   3E1D 2A 1A 32      [16] 2217 	ld	hl, (#(_v_cells + 0x0002) + 0)
   3E20 18 21         [12] 2218 	jr	00111$
                           2219 ;src/lib/video.c:507: case FLAG_GRID | FLAG_V_BOLT:
   3E22                    2220 00103$:
                           2221 ;src/lib/video.c:508: return v_cells[CELL_G_V];
   3E22 2A 1C 32      [16] 2222 	ld	hl, (#(_v_cells + 0x0004) + 0)
   3E25 18 1C         [12] 2223 	jr	00111$
                           2224 ;src/lib/video.c:510: case FLAG_GRID | FLAG_H_BOLT:
   3E27                    2225 00104$:
                           2226 ;src/lib/video.c:511: return v_cells[CELL_G_H];
   3E27 2A 1E 32      [16] 2227 	ld	hl, (#(_v_cells + 0x0006) + 0)
   3E2A 18 17         [12] 2228 	jr	00111$
                           2229 ;src/lib/video.c:513: case FLAG_GRID | FLAG_V_BOLT | FLAG_H_BOLT:
   3E2C                    2230 00105$:
                           2231 ;src/lib/video.c:514: return v_cells[CELL_G_V_H];
   3E2C 2A 20 32      [16] 2232 	ld	hl, (#(_v_cells + 0x0008) + 0)
   3E2F 18 12         [12] 2233 	jr	00111$
                           2234 ;src/lib/video.c:516: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT:
   3E31                    2235 00106$:
                           2236 ;src/lib/video.c:517: return v_cells[CELL_G_P_V];
   3E31 2A 22 32      [16] 2237 	ld	hl, (#(_v_cells + 0x000a) + 0)
   3E34 18 0D         [12] 2238 	jr	00111$
                           2239 ;src/lib/video.c:519: case FLAG_GRID | FLAG_POD | FLAG_H_BOLT:
   3E36                    2240 00107$:
                           2241 ;src/lib/video.c:520: return v_cells[CELL_G_P_H];
   3E36 2A 24 32      [16] 2242 	ld	hl, (#(_v_cells + 0x000c) + 0)
   3E39 18 08         [12] 2243 	jr	00111$
                           2244 ;src/lib/video.c:522: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT | FLAG_H_BOLT:
   3E3B                    2245 00108$:
                           2246 ;src/lib/video.c:523: return v_cells[CELL_G_P_V_H];
   3E3B 2A 26 32      [16] 2247 	ld	hl, (#(_v_cells + 0x000e) + 0)
   3E3E 18 03         [12] 2248 	jr	00111$
                           2249 ;src/lib/video.c:525: default:
   3E40                    2250 00109$:
                           2251 ;src/lib/video.c:526: return v_cells[CELL_G];
   3E40 2A 18 32      [16] 2252 	ld	hl, (#_v_cells + 0)
                           2253 ;src/lib/video.c:527: }
   3E43                    2254 00111$:
   3E43 DD E1         [14] 2255 	pop	ix
   3E45 C9            [10] 2256 	ret
                           2257 ;src/lib/video.c:531: void v_draw_player_bb(const i8 x, const i8 y) {
                           2258 ;	---------------------------------
                           2259 ; Function v_draw_player_bb
                           2260 ; ---------------------------------
   3E46                    2261 _v_draw_player_bb::
   3E46 DD E5         [15] 2262 	push	ix
   3E48 DD 21 00 00   [14] 2263 	ld	ix,#0
   3E4C DD 39         [15] 2264 	add	ix,sp
   3E4E 21 F7 FF      [10] 2265 	ld	hl, #-9
   3E51 39            [11] 2266 	add	hl, sp
   3E52 F9            [ 6] 2267 	ld	sp, hl
                           2268 ;src/lib/video.c:537: cpct_memset(v_player_buf, 0, sizeof(v_player_buf));
   3E53 21 0E 01      [10] 2269 	ld	hl, #0x010e
   3E56 E5            [11] 2270 	push	hl
   3E57 AF            [ 4] 2271 	xor	a, a
   3E58 F5            [11] 2272 	push	af
   3E59 33            [ 6] 2273 	inc	sp
   3E5A 21 86 A0      [10] 2274 	ld	hl, #_v_player_buf
   3E5D E5            [11] 2275 	push	hl
   3E5E CD 2E 91      [17] 2276 	call	_cpct_memset
                           2277 ;src/lib/video.c:538: for (i8 j = x; j < x + PLAYER_BUF_W; j++) {
   3E61 DD 7E 04      [19] 2278 	ld	a, 4 (ix)
   3E64 DD 77 FD      [19] 2279 	ld	-3 (ix), a
   3E67                    2280 00121$:
   3E67 DD 4E 04      [19] 2281 	ld	c, 4 (ix)
   3E6A DD 7E 04      [19] 2282 	ld	a, 4 (ix)
   3E6D 17            [ 4] 2283 	rla
   3E6E 9F            [ 4] 2284 	sbc	a, a
   3E6F 47            [ 4] 2285 	ld	b, a
   3E70 03            [ 6] 2286 	inc	bc
   3E71 03            [ 6] 2287 	inc	bc
   3E72 03            [ 6] 2288 	inc	bc
   3E73 DD 7E FD      [19] 2289 	ld	a, -3 (ix)
   3E76 DD 77 FB      [19] 2290 	ld	-5 (ix), a
   3E79 DD 7E FD      [19] 2291 	ld	a, -3 (ix)
   3E7C 17            [ 4] 2292 	rla
   3E7D 9F            [ 4] 2293 	sbc	a, a
   3E7E DD 77 FC      [19] 2294 	ld	-4 (ix), a
   3E81 DD 7E FB      [19] 2295 	ld	a, -5 (ix)
   3E84 91            [ 4] 2296 	sub	a, c
   3E85 DD 7E FC      [19] 2297 	ld	a, -4 (ix)
   3E88 98            [ 4] 2298 	sbc	a, b
   3E89 E2 8E 3E      [10] 2299 	jp	PO, 00179$
   3E8C EE 80         [ 7] 2300 	xor	a, #0x80
   3E8E                    2301 00179$:
   3E8E F2 9A 3F      [10] 2302 	jp	P, 00105$
                           2303 ;src/lib/video.c:539: for (i8 k = y; k < y + PLAYER_BUF_H; k++) {
   3E91 DD 7E 05      [19] 2304 	ld	a, 5 (ix)
   3E94 DD 77 FA      [19] 2305 	ld	-6 (ix), a
   3E97 DD 7E FD      [19] 2306 	ld	a, -3 (ix)
   3E9A DD 96 04      [19] 2307 	sub	a, 4 (ix)
   3E9D DD 77 F9      [19] 2308 	ld	-7 (ix), a
   3EA0 4F            [ 4] 2309 	ld	c, a
   3EA1 87            [ 4] 2310 	add	a, a
   3EA2 81            [ 4] 2311 	add	a, c
   3EA3 DD 77 F9      [19] 2312 	ld	-7 (ix), a
   3EA6                    2313 00119$:
   3EA6 DD 7E 05      [19] 2314 	ld	a, 5 (ix)
   3EA9 DD 77 FE      [19] 2315 	ld	-2 (ix), a
   3EAC DD 7E 05      [19] 2316 	ld	a, 5 (ix)
   3EAF 17            [ 4] 2317 	rla
   3EB0 9F            [ 4] 2318 	sbc	a, a
   3EB1 DD 77 FF      [19] 2319 	ld	-1 (ix), a
   3EB4 DD 7E FE      [19] 2320 	ld	a, -2 (ix)
   3EB7 C6 03         [ 7] 2321 	add	a, #0x03
   3EB9 DD 77 FE      [19] 2322 	ld	-2 (ix), a
   3EBC DD 7E FF      [19] 2323 	ld	a, -1 (ix)
   3EBF CE 00         [ 7] 2324 	adc	a, #0x00
   3EC1 DD 77 FF      [19] 2325 	ld	-1 (ix), a
   3EC4 DD 7E FA      [19] 2326 	ld	a, -6 (ix)
   3EC7 DD 77 F7      [19] 2327 	ld	-9 (ix), a
   3ECA DD 7E FA      [19] 2328 	ld	a, -6 (ix)
   3ECD 17            [ 4] 2329 	rla
   3ECE 9F            [ 4] 2330 	sbc	a, a
   3ECF DD 77 F8      [19] 2331 	ld	-8 (ix), a
   3ED2 DD 7E F7      [19] 2332 	ld	a, -9 (ix)
   3ED5 DD 96 FE      [19] 2333 	sub	a, -2 (ix)
   3ED8 DD 7E F8      [19] 2334 	ld	a, -8 (ix)
   3EDB DD 9E FF      [19] 2335 	sbc	a, -1 (ix)
   3EDE E2 E3 3E      [10] 2336 	jp	PO, 00180$
   3EE1 EE 80         [ 7] 2337 	xor	a, #0x80
   3EE3                    2338 00180$:
   3EE3 F2 94 3F      [10] 2339 	jp	P, 00122$
                           2340 ;src/lib/video.c:541: if (!u_bounds_check(j, k))
   3EE6 E1            [10] 2341 	pop	hl
   3EE7 E5            [11] 2342 	push	hl
   3EE8 E5            [11] 2343 	push	hl
   3EE9 DD 6E FB      [19] 2344 	ld	l,-5 (ix)
   3EEC DD 66 FC      [19] 2345 	ld	h,-4 (ix)
   3EEF E5            [11] 2346 	push	hl
   3EF0 CD D4 2E      [17] 2347 	call	_u_bounds_check
   3EF3 F1            [10] 2348 	pop	af
   3EF4 F1            [10] 2349 	pop	af
   3EF5 4D            [ 4] 2350 	ld	c, l
   3EF6 CB 41         [ 8] 2351 	bit	0, c
   3EF8 CA 8E 3F      [10] 2352 	jp	Z, 00103$
                           2353 ;src/lib/video.c:545: by = (k - y) * GRID_P_H;
   3EFB DD 7E FA      [19] 2354 	ld	a, -6 (ix)
   3EFE DD 96 05      [19] 2355 	sub	a, 5 (ix)
   3F01 4F            [ 4] 2356 	ld	c, a
   3F02 87            [ 4] 2357 	add	a, a
   3F03 87            [ 4] 2358 	add	a, a
   3F04 81            [ 4] 2359 	add	a, c
   3F05 87            [ 4] 2360 	add	a, a
                           2361 ;src/lib/video.c:547: b_pos = cpctm_spriteBufferPtr(v_player_buf, PLAYER_BUF_PW, bx, by);
   3F06 4F            [ 4] 2362 	ld	c,a
   3F07 06 00         [ 7] 2363 	ld	b,#0x00
   3F09 69            [ 4] 2364 	ld	l, c
   3F0A 60            [ 4] 2365 	ld	h, b
   3F0B 29            [11] 2366 	add	hl, hl
   3F0C 29            [11] 2367 	add	hl, hl
   3F0D 29            [11] 2368 	add	hl, hl
   3F0E 09            [11] 2369 	add	hl, bc
   3F0F 11 86 A0      [10] 2370 	ld	de, #_v_player_buf
   3F12 19            [11] 2371 	add	hl, de
   3F13 DD 7E F9      [19] 2372 	ld	a, -7 (ix)
   3F16 85            [ 4] 2373 	add	a, l
   3F17 4F            [ 4] 2374 	ld	c, a
   3F18 3E 00         [ 7] 2375 	ld	a, #0x00
   3F1A 8C            [ 4] 2376 	adc	a, h
   3F1B 47            [ 4] 2377 	ld	b, a
                           2378 ;src/lib/video.c:548: cell = g_level[u_get_xy(j, k)];
   3F1C C5            [11] 2379 	push	bc
   3F1D D1            [10] 2380 	pop	de
   3F1E E1            [10] 2381 	pop	hl
   3F1F E5            [11] 2382 	push	hl
   3F20 D5            [11] 2383 	push	de
   3F21 E5            [11] 2384 	push	hl
   3F22 DD 6E FB      [19] 2385 	ld	l,-5 (ix)
   3F25 DD 66 FC      [19] 2386 	ld	h,-4 (ix)
   3F28 E5            [11] 2387 	push	hl
   3F29 CD 51 2B      [17] 2388 	call	_u_get_xy
   3F2C F1            [10] 2389 	pop	af
   3F2D F1            [10] 2390 	pop	af
   3F2E C1            [10] 2391 	pop	bc
   3F2F 11 43 9E      [10] 2392 	ld	de, #_g_level
   3F32 19            [11] 2393 	add	hl, de
   3F33 7E            [ 7] 2394 	ld	a, (hl)
                           2395 ;src/lib/video.c:500: switch (value) {
   3F34 FE 01         [ 7] 2396 	cp	a, #0x01
   3F36 28 1E         [12] 2397 	jr	Z,00106$
   3F38 FE 03         [ 7] 2398 	cp	a, #0x03
   3F3A 28 1F         [12] 2399 	jr	Z,00107$
   3F3C FE 05         [ 7] 2400 	cp	a, #0x05
   3F3E 28 20         [12] 2401 	jr	Z,00108$
   3F40 FE 07         [ 7] 2402 	cp	a, #0x07
   3F42 28 2B         [12] 2403 	jr	Z,00111$
   3F44 FE 09         [ 7] 2404 	cp	a, #0x09
   3F46 28 1D         [12] 2405 	jr	Z,00109$
   3F48 FE 0B         [ 7] 2406 	cp	a, #0x0b
   3F4A 28 28         [12] 2407 	jr	Z,00112$
   3F4C FE 0D         [ 7] 2408 	cp	a, #0x0d
   3F4E 28 1A         [12] 2409 	jr	Z,00110$
   3F50 D6 0F         [ 7] 2410 	sub	a, #0x0f
   3F52 28 25         [12] 2411 	jr	Z,00113$
   3F54 18 28         [12] 2412 	jr	00114$
                           2413 ;src/lib/video.c:501: case FLAG_GRID:
   3F56                    2414 00106$:
                           2415 ;src/lib/video.c:502: return v_cells[CELL_G];
   3F56 2A 18 32      [16] 2416 	ld	hl, (#_v_cells + 0)
   3F59 18 26         [12] 2417 	jr	00116$
                           2418 ;src/lib/video.c:504: case FLAG_GRID | FLAG_POD:
   3F5B                    2419 00107$:
                           2420 ;src/lib/video.c:505: return v_cells[CELL_G_P];
   3F5B 2A 1A 32      [16] 2421 	ld	hl, (#_v_cells + 2)
   3F5E 18 21         [12] 2422 	jr	00116$
                           2423 ;src/lib/video.c:507: case FLAG_GRID | FLAG_V_BOLT:
   3F60                    2424 00108$:
                           2425 ;src/lib/video.c:508: return v_cells[CELL_G_V];
   3F60 2A 1C 32      [16] 2426 	ld	hl, (#_v_cells + 4)
   3F63 18 1C         [12] 2427 	jr	00116$
                           2428 ;src/lib/video.c:510: case FLAG_GRID | FLAG_H_BOLT:
   3F65                    2429 00109$:
                           2430 ;src/lib/video.c:511: return v_cells[CELL_G_H];
   3F65 2A 1E 32      [16] 2431 	ld	hl, (#_v_cells + 6)
   3F68 18 17         [12] 2432 	jr	00116$
                           2433 ;src/lib/video.c:513: case FLAG_GRID | FLAG_V_BOLT | FLAG_H_BOLT:
   3F6A                    2434 00110$:
                           2435 ;src/lib/video.c:514: return v_cells[CELL_G_V_H];
   3F6A 2A 20 32      [16] 2436 	ld	hl, (#_v_cells + 8)
   3F6D 18 12         [12] 2437 	jr	00116$
                           2438 ;src/lib/video.c:516: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT:
   3F6F                    2439 00111$:
                           2440 ;src/lib/video.c:517: return v_cells[CELL_G_P_V];
   3F6F 2A 22 32      [16] 2441 	ld	hl, (#_v_cells + 10)
   3F72 18 0D         [12] 2442 	jr	00116$
                           2443 ;src/lib/video.c:519: case FLAG_GRID | FLAG_POD | FLAG_H_BOLT:
   3F74                    2444 00112$:
                           2445 ;src/lib/video.c:520: return v_cells[CELL_G_P_H];
   3F74 2A 24 32      [16] 2446 	ld	hl, (#_v_cells + 12)
   3F77 18 08         [12] 2447 	jr	00116$
                           2448 ;src/lib/video.c:522: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT | FLAG_H_BOLT:
   3F79                    2449 00113$:
                           2450 ;src/lib/video.c:523: return v_cells[CELL_G_P_V_H];
   3F79 2A 26 32      [16] 2451 	ld	hl, (#_v_cells + 14)
   3F7C 18 03         [12] 2452 	jr	00116$
                           2453 ;src/lib/video.c:525: default:
   3F7E                    2454 00114$:
                           2455 ;src/lib/video.c:526: return v_cells[CELL_G];
   3F7E 2A 18 32      [16] 2456 	ld	hl, (#_v_cells + 0)
                           2457 ;src/lib/video.c:549: spr = v_get_sprite_p(cell);
   3F81                    2458 00116$:
                           2459 ;src/lib/video.c:550: cpct_drawToSpriteBuffer(PLAYER_BUF_PW, b_pos, GRID_P_W, GRID_P_H, spr);
   3F81 E5            [11] 2460 	push	hl
   3F82 21 03 0A      [10] 2461 	ld	hl, #0x0a03
   3F85 E5            [11] 2462 	push	hl
   3F86 C5            [11] 2463 	push	bc
   3F87 21 09 00      [10] 2464 	ld	hl, #0x0009
   3F8A E5            [11] 2465 	push	hl
   3F8B CD 31 90      [17] 2466 	call	_cpct_drawToSpriteBuffer
   3F8E                    2467 00103$:
                           2468 ;src/lib/video.c:539: for (i8 k = y; k < y + PLAYER_BUF_H; k++) {
   3F8E DD 34 FA      [23] 2469 	inc	-6 (ix)
   3F91 C3 A6 3E      [10] 2470 	jp	00119$
   3F94                    2471 00122$:
                           2472 ;src/lib/video.c:538: for (i8 j = x; j < x + PLAYER_BUF_W; j++) {
   3F94 DD 34 FD      [23] 2473 	inc	-3 (ix)
   3F97 C3 67 3E      [10] 2474 	jp	00121$
   3F9A                    2475 00105$:
                           2476 ;src/lib/video.c:555: px = x * GRID_P_W;
   3F9A DD 4E 04      [19] 2477 	ld	c, 4 (ix)
   3F9D 79            [ 4] 2478 	ld	a, c
   3F9E CB 07         [ 8] 2479 	rlc	a
   3FA0 9F            [ 4] 2480 	sbc	a, a
   3FA1 47            [ 4] 2481 	ld	b, a
   3FA2 69            [ 4] 2482 	ld	l, c
   3FA3 60            [ 4] 2483 	ld	h, b
   3FA4 29            [11] 2484 	add	hl, hl
   3FA5 09            [11] 2485 	add	hl, bc
   3FA6 4D            [ 4] 2486 	ld	c, l
                           2487 ;src/lib/video.c:556: py = y * GRID_P_H;
   3FA7 DD 5E 05      [19] 2488 	ld	e, 5 (ix)
   3FAA 7B            [ 4] 2489 	ld	a, e
   3FAB CB 07         [ 8] 2490 	rlc	a
   3FAD 9F            [ 4] 2491 	sbc	a, a
   3FAE 57            [ 4] 2492 	ld	d, a
   3FAF 6B            [ 4] 2493 	ld	l, e
   3FB0 62            [ 4] 2494 	ld	h, d
   3FB1 29            [11] 2495 	add	hl, hl
   3FB2 29            [11] 2496 	add	hl, hl
   3FB3 19            [11] 2497 	add	hl, de
   3FB4 29            [11] 2498 	add	hl, hl
                           2499 ;src/lib/video.c:558: v_pos = v_get_pos(GRID_LOC_X + px, GRID_LOC_Y + py);
   3FB5 7D            [ 4] 2500 	ld	a, l
   3FB6 C6 12         [ 7] 2501 	add	a, #0x12
   3FB8 57            [ 4] 2502 	ld	d, a
   3FB9 0C            [ 4] 2503 	inc	c
   3FBA 0C            [ 4] 2504 	inc	c
                           2505 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   3FBB 59            [ 4] 2506 	ld	e, c
   3FBC D5            [11] 2507 	push	de
   3FBD 21 00 C0      [10] 2508 	ld	hl, #0xc000
   3FC0 E5            [11] 2509 	push	hl
   3FC1 CD 09 92      [17] 2510 	call	_cpct_getScreenPtr
                           2511 ;src/lib/video.c:558: v_pos = v_get_pos(GRID_LOC_X + px, GRID_LOC_Y + py);
                           2512 ;src/lib/video.c:559: cpct_drawSprite(v_player_buf, v_pos, PLAYER_BUF_PW, PLAYER_BUF_PH);
   3FC4 01 09 1E      [10] 2513 	ld	bc, #0x1e09
   3FC7 C5            [11] 2514 	push	bc
   3FC8 E5            [11] 2515 	push	hl
   3FC9 21 86 A0      [10] 2516 	ld	hl, #_v_player_buf
   3FCC E5            [11] 2517 	push	hl
   3FCD CD 97 8D      [17] 2518 	call	_cpct_drawSprite
   3FD0 DD F9         [10] 2519 	ld	sp, ix
   3FD2 DD E1         [14] 2520 	pop	ix
   3FD4 C9            [10] 2521 	ret
                           2522 ;src/lib/video.c:563: static void v_generate_sprite(u8 *addr, const u8 mask, const u8 level) {
                           2523 ;	---------------------------------
                           2524 ; Function v_generate_sprite
                           2525 ; ---------------------------------
   3FD5                    2526 _v_generate_sprite:
   3FD5 DD E5         [15] 2527 	push	ix
   3FD7 DD 21 00 00   [14] 2528 	ld	ix,#0
   3FDB DD 39         [15] 2529 	add	ix,sp
   3FDD F5            [11] 2530 	push	af
                           2531 ;src/lib/video.c:565: const u8 bg = g_game_grid_bg[level - 1];
   3FDE 11 87 67      [10] 2532 	ld	de, #_g_game_grid_bg+0
   3FE1 DD 4E 07      [19] 2533 	ld	c, 7 (ix)
   3FE4 0D            [ 4] 2534 	dec	c
   3FE5 69            [ 4] 2535 	ld	l,c
   3FE6 26 00         [ 7] 2536 	ld	h,#0x00
   3FE8 19            [11] 2537 	add	hl, de
   3FE9 5E            [ 7] 2538 	ld	e, (hl)
                           2539 ;src/lib/video.c:566: const u8 fg = g_game_grid_fg[level - 1];
   3FEA 21 8F 67      [10] 2540 	ld	hl, #_g_game_grid_fg+0
   3FED 06 00         [ 7] 2541 	ld	b, #0x00
   3FEF 09            [11] 2542 	add	hl, bc
   3FF0 7E            [ 7] 2543 	ld	a, (hl)
   3FF1 DD 77 FE      [19] 2544 	ld	-2 (ix), a
                           2545 ;src/lib/video.c:567: const u8 bt = g_game_grid_bt[level - 1];
   3FF4 21 97 67      [10] 2546 	ld	hl, #_g_game_grid_bt+0
   3FF7 06 00         [ 7] 2547 	ld	b,#0x00
   3FF9 09            [11] 2548 	add	hl, bc
   3FFA 7E            [ 7] 2549 	ld	a, (hl)
   3FFB DD 77 FF      [19] 2550 	ld	-1 (ix), a
                           2551 ;src/lib/video.c:570: spr = cpctm_spriteBufferPtr(addr, CELL_BUF_PW, 0, 0);
   3FFE DD 4E 04      [19] 2552 	ld	c,4 (ix)
   4001 DD 46 05      [19] 2553 	ld	b,5 (ix)
                           2554 ;src/lib/video.c:573: cpct_drawToSpriteBuffer(CELL_BUF_PW, spr, CELL_BUF_PW, CELL_BUF_PH,
                           2555 ;src/lib/video.c:572: if (mask & FLAG_GRID)
   4004 DD CB 06 46   [20] 2556 	bit	0, 6 (ix)
   4008 28 19         [12] 2557 	jr	Z,00102$
                           2558 ;src/lib/video.c:574: grid_bg_ts[bg]);
   400A 6B            [ 4] 2559 	ld	l, e
   400B 26 00         [ 7] 2560 	ld	h, #0x00
   400D 29            [11] 2561 	add	hl, hl
   400E 11 40 6F      [10] 2562 	ld	de, #_grid_bg_ts
   4011 19            [11] 2563 	add	hl, de
   4012 5E            [ 7] 2564 	ld	e, (hl)
   4013 23            [ 6] 2565 	inc	hl
   4014 56            [ 7] 2566 	ld	d, (hl)
                           2567 ;src/lib/video.c:573: cpct_drawToSpriteBuffer(CELL_BUF_PW, spr, CELL_BUF_PW, CELL_BUF_PH,
   4015 C5            [11] 2568 	push	bc
   4016 D5            [11] 2569 	push	de
   4017 21 03 0A      [10] 2570 	ld	hl, #0x0a03
   401A E5            [11] 2571 	push	hl
   401B C5            [11] 2572 	push	bc
   401C 26 00         [ 7] 2573 	ld	h, #0x00
   401E E5            [11] 2574 	push	hl
   401F CD 31 90      [17] 2575 	call	_cpct_drawToSpriteBuffer
   4022 C1            [10] 2576 	pop	bc
   4023                    2577 00102$:
                           2578 ;src/lib/video.c:575: if (mask & FLAG_POD)
   4023 DD CB 06 4E   [20] 2579 	bit	1, 6 (ix)
   4027 28 1B         [12] 2580 	jr	Z,00104$
                           2581 ;src/lib/video.c:577: grid_fg_ts[fg]);
   4029 11 20 70      [10] 2582 	ld	de, #_grid_fg_ts+0
   402C DD 6E FE      [19] 2583 	ld	l, -2 (ix)
   402F 26 00         [ 7] 2584 	ld	h, #0x00
   4031 29            [11] 2585 	add	hl, hl
   4032 19            [11] 2586 	add	hl, de
   4033 5E            [ 7] 2587 	ld	e, (hl)
   4034 23            [ 6] 2588 	inc	hl
   4035 56            [ 7] 2589 	ld	d, (hl)
                           2590 ;src/lib/video.c:576: cpct_drawToSpriteBufferMasked(CELL_BUF_PW, spr, CELL_BUF_PW, CELL_BUF_PH,
   4036 C5            [11] 2591 	push	bc
   4037 D5            [11] 2592 	push	de
   4038 21 03 0A      [10] 2593 	ld	hl, #0x0a03
   403B E5            [11] 2594 	push	hl
   403C C5            [11] 2595 	push	bc
   403D 26 00         [ 7] 2596 	ld	h, #0x00
   403F E5            [11] 2597 	push	hl
   4040 CD 5D 92      [17] 2598 	call	_cpct_drawToSpriteBufferMasked
   4043 C1            [10] 2599 	pop	bc
   4044                    2600 00104$:
                           2601 ;src/lib/video.c:578: if (mask & FLAG_V_BOLT)
   4044 DD CB 06 56   [20] 2602 	bit	2, 6 (ix)
   4048 28 1D         [12] 2603 	jr	Z,00106$
                           2604 ;src/lib/video.c:580: grid_fg_ts[bt + 2]);
   404A 11 20 70      [10] 2605 	ld	de, #_grid_fg_ts+0
   404D DD 6E FF      [19] 2606 	ld	l, -1 (ix)
   4050 2C            [ 4] 2607 	inc	l
   4051 2C            [ 4] 2608 	inc	l
   4052 26 00         [ 7] 2609 	ld	h, #0x00
   4054 29            [11] 2610 	add	hl, hl
   4055 19            [11] 2611 	add	hl, de
   4056 5E            [ 7] 2612 	ld	e, (hl)
   4057 23            [ 6] 2613 	inc	hl
   4058 56            [ 7] 2614 	ld	d, (hl)
                           2615 ;src/lib/video.c:579: cpct_drawToSpriteBufferMasked(CELL_BUF_PW, spr, CELL_BUF_PW, CELL_BUF_PH,
   4059 C5            [11] 2616 	push	bc
   405A D5            [11] 2617 	push	de
   405B 21 03 0A      [10] 2618 	ld	hl, #0x0a03
   405E E5            [11] 2619 	push	hl
   405F C5            [11] 2620 	push	bc
   4060 26 00         [ 7] 2621 	ld	h, #0x00
   4062 E5            [11] 2622 	push	hl
   4063 CD 5D 92      [17] 2623 	call	_cpct_drawToSpriteBufferMasked
   4066 C1            [10] 2624 	pop	bc
   4067                    2625 00106$:
                           2626 ;src/lib/video.c:581: if (mask & FLAG_H_BOLT)
   4067 DD CB 06 5E   [20] 2627 	bit	3, 6 (ix)
   406B 28 19         [12] 2628 	jr	Z,00109$
                           2629 ;src/lib/video.c:583: grid_fg_ts[bt]);
   406D 11 20 70      [10] 2630 	ld	de, #_grid_fg_ts+0
   4070 DD 6E FF      [19] 2631 	ld	l, -1 (ix)
   4073 26 00         [ 7] 2632 	ld	h, #0x00
   4075 29            [11] 2633 	add	hl, hl
   4076 19            [11] 2634 	add	hl, de
   4077 5E            [ 7] 2635 	ld	e, (hl)
   4078 23            [ 6] 2636 	inc	hl
   4079 56            [ 7] 2637 	ld	d, (hl)
                           2638 ;src/lib/video.c:582: cpct_drawToSpriteBufferMasked(CELL_BUF_PW, spr, CELL_BUF_PW, CELL_BUF_PH,
   407A D5            [11] 2639 	push	de
   407B 21 03 0A      [10] 2640 	ld	hl, #0x0a03
   407E E5            [11] 2641 	push	hl
   407F C5            [11] 2642 	push	bc
   4080 26 00         [ 7] 2643 	ld	h, #0x00
   4082 E5            [11] 2644 	push	hl
   4083 CD 5D 92      [17] 2645 	call	_cpct_drawToSpriteBufferMasked
   4086                    2646 00109$:
   4086 DD F9         [10] 2647 	ld	sp, ix
   4088 DD E1         [14] 2648 	pop	ix
   408A C9            [10] 2649 	ret
                           2650 ;src/lib/video.c:587: static void v_draw_grid_cell(const u8 x, const u8 y) {
                           2651 ;	---------------------------------
                           2652 ; Function v_draw_grid_cell
                           2653 ; ---------------------------------
   408B                    2654 _v_draw_grid_cell:
   408B DD E5         [15] 2655 	push	ix
   408D DD 21 00 00   [14] 2656 	ld	ix,#0
   4091 DD 39         [15] 2657 	add	ix,sp
                           2658 ;src/lib/video.c:593: idx = u_get_xy(x, y);
   4093 DD 5E 05      [19] 2659 	ld	e, 5 (ix)
   4096 16 00         [ 7] 2660 	ld	d, #0x00
   4098 DD 4E 04      [19] 2661 	ld	c, 4 (ix)
   409B 06 00         [ 7] 2662 	ld	b, #0x00
   409D D5            [11] 2663 	push	de
   409E C5            [11] 2664 	push	bc
   409F CD 51 2B      [17] 2665 	call	_u_get_xy
   40A2 F1            [10] 2666 	pop	af
   40A3 F1            [10] 2667 	pop	af
   40A4 4D            [ 4] 2668 	ld	c, l
   40A5 44            [ 4] 2669 	ld	b, h
                           2670 ;src/lib/video.c:595: cell = g_level[idx];
   40A6 21 43 9E      [10] 2671 	ld	hl, #_g_level+0
   40A9 09            [11] 2672 	add	hl, bc
   40AA 7E            [ 7] 2673 	ld	a, (hl)
                           2674 ;src/lib/video.c:500: switch (value) {
   40AB FE 01         [ 7] 2675 	cp	a, #0x01
   40AD 28 1E         [12] 2676 	jr	Z,00101$
   40AF FE 03         [ 7] 2677 	cp	a, #0x03
   40B1 28 20         [12] 2678 	jr	Z,00102$
   40B3 FE 05         [ 7] 2679 	cp	a, #0x05
   40B5 28 22         [12] 2680 	jr	Z,00103$
   40B7 FE 07         [ 7] 2681 	cp	a, #0x07
   40B9 28 30         [12] 2682 	jr	Z,00106$
   40BB FE 09         [ 7] 2683 	cp	a, #0x09
   40BD 28 20         [12] 2684 	jr	Z,00104$
   40BF FE 0B         [ 7] 2685 	cp	a, #0x0b
   40C1 28 2E         [12] 2686 	jr	Z,00107$
   40C3 FE 0D         [ 7] 2687 	cp	a, #0x0d
   40C5 28 1E         [12] 2688 	jr	Z,00105$
   40C7 D6 0F         [ 7] 2689 	sub	a, #0x0f
   40C9 28 2C         [12] 2690 	jr	Z,00108$
   40CB 18 30         [12] 2691 	jr	00109$
                           2692 ;src/lib/video.c:501: case FLAG_GRID:
   40CD                    2693 00101$:
                           2694 ;src/lib/video.c:502: return v_cells[CELL_G];
   40CD ED 4B 18 32   [20] 2695 	ld	bc, (#_v_cells + 0)
   40D1 18 2E         [12] 2696 	jr	00111$
                           2697 ;src/lib/video.c:504: case FLAG_GRID | FLAG_POD:
   40D3                    2698 00102$:
                           2699 ;src/lib/video.c:505: return v_cells[CELL_G_P];
   40D3 ED 4B 1A 32   [20] 2700 	ld	bc, (#(_v_cells + 0x0002) + 0)
   40D7 18 28         [12] 2701 	jr	00111$
                           2702 ;src/lib/video.c:507: case FLAG_GRID | FLAG_V_BOLT:
   40D9                    2703 00103$:
                           2704 ;src/lib/video.c:508: return v_cells[CELL_G_V];
   40D9 ED 4B 1C 32   [20] 2705 	ld	bc, (#(_v_cells + 0x0004) + 0)
   40DD 18 22         [12] 2706 	jr	00111$
                           2707 ;src/lib/video.c:510: case FLAG_GRID | FLAG_H_BOLT:
   40DF                    2708 00104$:
                           2709 ;src/lib/video.c:511: return v_cells[CELL_G_H];
   40DF ED 4B 1E 32   [20] 2710 	ld	bc, (#(_v_cells + 0x0006) + 0)
   40E3 18 1C         [12] 2711 	jr	00111$
                           2712 ;src/lib/video.c:513: case FLAG_GRID | FLAG_V_BOLT | FLAG_H_BOLT:
   40E5                    2713 00105$:
                           2714 ;src/lib/video.c:514: return v_cells[CELL_G_V_H];
   40E5 ED 4B 20 32   [20] 2715 	ld	bc, (#(_v_cells + 0x0008) + 0)
   40E9 18 16         [12] 2716 	jr	00111$
                           2717 ;src/lib/video.c:516: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT:
   40EB                    2718 00106$:
                           2719 ;src/lib/video.c:517: return v_cells[CELL_G_P_V];
   40EB ED 4B 22 32   [20] 2720 	ld	bc, (#(_v_cells + 0x000a) + 0)
   40EF 18 10         [12] 2721 	jr	00111$
                           2722 ;src/lib/video.c:519: case FLAG_GRID | FLAG_POD | FLAG_H_BOLT:
   40F1                    2723 00107$:
                           2724 ;src/lib/video.c:520: return v_cells[CELL_G_P_H];
   40F1 ED 4B 24 32   [20] 2725 	ld	bc, (#(_v_cells + 0x000c) + 0)
   40F5 18 0A         [12] 2726 	jr	00111$
                           2727 ;src/lib/video.c:522: case FLAG_GRID | FLAG_POD | FLAG_V_BOLT | FLAG_H_BOLT:
   40F7                    2728 00108$:
                           2729 ;src/lib/video.c:523: return v_cells[CELL_G_P_V_H];
   40F7 ED 4B 26 32   [20] 2730 	ld	bc, (#(_v_cells + 0x000e) + 0)
   40FB 18 04         [12] 2731 	jr	00111$
                           2732 ;src/lib/video.c:525: default:
   40FD                    2733 00109$:
                           2734 ;src/lib/video.c:526: return v_cells[CELL_G];
   40FD ED 4B 18 32   [20] 2735 	ld	bc, (#_v_cells + 0)
                           2736 ;src/lib/video.c:596: spr = v_get_sprite_p(cell);
   4101                    2737 00111$:
                           2738 ;src/lib/video.c:598: px = x * GRID_P_W;
   4101 DD 5E 04      [19] 2739 	ld	e,4 (ix)
   4104 16 00         [ 7] 2740 	ld	d,#0x00
   4106 6B            [ 4] 2741 	ld	l, e
   4107 62            [ 4] 2742 	ld	h, d
   4108 29            [11] 2743 	add	hl, hl
   4109 19            [11] 2744 	add	hl, de
                           2745 ;src/lib/video.c:599: py = y * GRID_P_H;
   410A E5            [11] 2746 	push	hl
   410B DD 5E 05      [19] 2747 	ld	e,5 (ix)
   410E 16 00         [ 7] 2748 	ld	d,#0x00
   4110 6B            [ 4] 2749 	ld	l, e
   4111 62            [ 4] 2750 	ld	h, d
   4112 29            [11] 2751 	add	hl, hl
   4113 29            [11] 2752 	add	hl, hl
   4114 19            [11] 2753 	add	hl, de
   4115 29            [11] 2754 	add	hl, hl
   4116 D1            [10] 2755 	pop	de
                           2756 ;src/lib/video.c:602: v_pos = v_get_pos(GRID_LOC_X + px, GRID_LOC_Y + py);
   4117 7D            [ 4] 2757 	ld	a, l
   4118 C6 12         [ 7] 2758 	add	a, #0x12
   411A 67            [ 4] 2759 	ld	h, a
   411B 53            [ 4] 2760 	ld	d, e
   411C 14            [ 4] 2761 	inc	d
   411D 14            [ 4] 2762 	inc	d
                           2763 ;src/lib/video.c:221: return cpct_getScreenPtr(CPCT_VMEM_START, x, y);
   411E C5            [11] 2764 	push	bc
   411F 6A            [ 4] 2765 	ld	l, d
   4120 E5            [11] 2766 	push	hl
   4121 21 00 C0      [10] 2767 	ld	hl, #0xc000
   4124 E5            [11] 2768 	push	hl
   4125 CD 09 92      [17] 2769 	call	_cpct_getScreenPtr
   4128 C1            [10] 2770 	pop	bc
                           2771 ;src/lib/video.c:602: v_pos = v_get_pos(GRID_LOC_X + px, GRID_LOC_Y + py);
                           2772 ;src/lib/video.c:603: cpct_drawSprite(spr, v_pos, GRID_P_W, GRID_P_H);
   4129 11 03 0A      [10] 2773 	ld	de, #0x0a03
   412C D5            [11] 2774 	push	de
   412D E5            [11] 2775 	push	hl
   412E C5            [11] 2776 	push	bc
   412F CD 97 8D      [17] 2777 	call	_cpct_drawSprite
   4132 DD E1         [14] 2778 	pop	ix
   4134 C9            [10] 2779 	ret
                           2780 ;src/lib/video.c:607: void v_draw_grid(void) {
                           2781 ;	---------------------------------
                           2782 ; Function v_draw_grid
                           2783 ; ---------------------------------
   4135                    2784 _v_draw_grid::
                           2785 ;src/lib/video.c:610: for (int x = 0; x < GRID_U_W; x++) {
   4135 01 00 00      [10] 2786 	ld	bc, #0x0000
   4138                    2787 00107$:
   4138 79            [ 4] 2788 	ld	a, c
   4139 D6 19         [ 7] 2789 	sub	a, #0x19
   413B 78            [ 4] 2790 	ld	a, b
   413C 17            [ 4] 2791 	rla
   413D 3F            [ 4] 2792 	ccf
   413E 1F            [ 4] 2793 	rra
   413F DE 80         [ 7] 2794 	sbc	a, #0x80
   4141 D0            [11] 2795 	ret	NC
                           2796 ;src/lib/video.c:611: for (int y = 0; y < GRID_U_H; y++) {
   4142 11 00 00      [10] 2797 	ld	de, #0x0000
   4145                    2798 00104$:
   4145 7B            [ 4] 2799 	ld	a, e
   4146 D6 11         [ 7] 2800 	sub	a, #0x11
   4148 7A            [ 4] 2801 	ld	a, d
   4149 17            [ 4] 2802 	rla
   414A 3F            [ 4] 2803 	ccf
   414B 1F            [ 4] 2804 	rra
   414C DE 80         [ 7] 2805 	sbc	a, #0x80
   414E 30 11         [12] 2806 	jr	NC,00108$
                           2807 ;src/lib/video.c:612: v_draw_grid_cell(x, y);
   4150 63            [ 4] 2808 	ld	h, e
   4151 79            [ 4] 2809 	ld	a, c
   4152 C5            [11] 2810 	push	bc
   4153 D5            [11] 2811 	push	de
   4154 E5            [11] 2812 	push	hl
   4155 33            [ 6] 2813 	inc	sp
   4156 F5            [11] 2814 	push	af
   4157 33            [ 6] 2815 	inc	sp
   4158 CD 8B 40      [17] 2816 	call	_v_draw_grid_cell
   415B F1            [10] 2817 	pop	af
   415C D1            [10] 2818 	pop	de
   415D C1            [10] 2819 	pop	bc
                           2820 ;src/lib/video.c:611: for (int y = 0; y < GRID_U_H; y++) {
   415E 13            [ 6] 2821 	inc	de
   415F 18 E4         [12] 2822 	jr	00104$
   4161                    2823 00108$:
                           2824 ;src/lib/video.c:610: for (int x = 0; x < GRID_U_W; x++) {
   4161 03            [ 6] 2825 	inc	bc
   4162 18 D4         [12] 2826 	jr	00107$
                           2827 ;src/lib/video.c:617: void v_scrub_grid_edges_slice(void) {
                           2828 ;	---------------------------------
                           2829 ; Function v_scrub_grid_edges_slice
                           2830 ; ---------------------------------
   4164                    2831 _v_scrub_grid_edges_slice::
                           2832 ;src/lib/video.c:619: u8 idx = v_edge_scrub_idx++;
   4164 FD 21 9C A2   [14] 2833 	ld	iy, #_v_edge_scrub_idx
   4168 FD 46 00      [19] 2834 	ld	b, 0 (iy)
   416B FD 34 00      [23] 2835 	inc	0 (iy)
                           2836 ;src/lib/video.c:622: if (idx < GRID_U_W) {
   416E 78            [ 4] 2837 	ld	a, b
   416F D6 19         [ 7] 2838 	sub	a, #0x19
   4171 30 0A         [12] 2839 	jr	NC,00102$
                           2840 ;src/lib/video.c:623: v_draw_grid_cell(idx, 0);
   4173 AF            [ 4] 2841 	xor	a, a
   4174 F5            [11] 2842 	push	af
   4175 33            [ 6] 2843 	inc	sp
   4176 C5            [11] 2844 	push	bc
   4177 33            [ 6] 2845 	inc	sp
   4178 CD 8B 40      [17] 2846 	call	_v_draw_grid_cell
   417B F1            [10] 2847 	pop	af
                           2848 ;src/lib/video.c:624: return;
   417C C9            [10] 2849 	ret
   417D                    2850 00102$:
                           2851 ;src/lib/video.c:627: idx -= GRID_U_W;
   417D 78            [ 4] 2852 	ld	a, b
   417E C6 E7         [ 7] 2853 	add	a, #0xe7
                           2854 ;src/lib/video.c:630: if (idx < GRID_U_W) {
   4180 47            [ 4] 2855 	ld	b,a
   4181 D6 19         [ 7] 2856 	sub	a, #0x19
   4183 30 0B         [12] 2857 	jr	NC,00104$
                           2858 ;src/lib/video.c:631: v_draw_grid_cell(idx, GRID_U_H - 1);
   4185 3E 10         [ 7] 2859 	ld	a, #0x10
   4187 F5            [11] 2860 	push	af
   4188 33            [ 6] 2861 	inc	sp
   4189 C5            [11] 2862 	push	bc
   418A 33            [ 6] 2863 	inc	sp
   418B CD 8B 40      [17] 2864 	call	_v_draw_grid_cell
   418E F1            [10] 2865 	pop	af
                           2866 ;src/lib/video.c:632: return;
   418F C9            [10] 2867 	ret
   4190                    2868 00104$:
                           2869 ;src/lib/video.c:635: idx -= GRID_U_W;
   4190 78            [ 4] 2870 	ld	a, b
   4191 C6 E7         [ 7] 2871 	add	a, #0xe7
                           2872 ;src/lib/video.c:638: if (idx < GRID_U_H - 2) {
   4193 FE 0F         [ 7] 2873 	cp	a, #0x0f
   4195 30 0C         [12] 2874 	jr	NC,00106$
                           2875 ;src/lib/video.c:639: v_draw_grid_cell(0, idx + 1);
   4197 47            [ 4] 2876 	ld	b, a
   4198 04            [ 4] 2877 	inc	b
   4199 C5            [11] 2878 	push	bc
   419A 33            [ 6] 2879 	inc	sp
   419B AF            [ 4] 2880 	xor	a, a
   419C F5            [11] 2881 	push	af
   419D 33            [ 6] 2882 	inc	sp
   419E CD 8B 40      [17] 2883 	call	_v_draw_grid_cell
   41A1 F1            [10] 2884 	pop	af
                           2885 ;src/lib/video.c:640: return;
   41A2 C9            [10] 2886 	ret
   41A3                    2887 00106$:
                           2888 ;src/lib/video.c:643: idx -= (GRID_U_H - 2);
   41A3 C6 F1         [ 7] 2889 	add	a, #0xf1
                           2890 ;src/lib/video.c:646: if (idx < GRID_U_H - 2) {
   41A5 FE 0F         [ 7] 2891 	cp	a, #0x0f
   41A7 30 0D         [12] 2892 	jr	NC,00108$
                           2893 ;src/lib/video.c:647: v_draw_grid_cell(GRID_U_W - 1, idx + 1);
   41A9 47            [ 4] 2894 	ld	b, a
   41AA 04            [ 4] 2895 	inc	b
   41AB C5            [11] 2896 	push	bc
   41AC 33            [ 6] 2897 	inc	sp
   41AD 3E 18         [ 7] 2898 	ld	a, #0x18
   41AF F5            [11] 2899 	push	af
   41B0 33            [ 6] 2900 	inc	sp
   41B1 CD 8B 40      [17] 2901 	call	_v_draw_grid_cell
   41B4 F1            [10] 2902 	pop	af
                           2903 ;src/lib/video.c:648: return;
   41B5 C9            [10] 2904 	ret
   41B6                    2905 00108$:
                           2906 ;src/lib/video.c:652: v_edge_scrub_idx = 0;
   41B6 21 9C A2      [10] 2907 	ld	hl,#_v_edge_scrub_idx + 0
   41B9 36 00         [10] 2908 	ld	(hl), #0x00
   41BB C9            [10] 2909 	ret
                           2910 	.area _CODE
                           2911 	.area _INITIALIZER
   A32C                    2912 __xinit__v_int_idx:
   A32C 00                 2913 	.db #0x00	; 0
   A32D                    2914 __xinit__v_pal_idx:
   A32D 00                 2915 	.db #0x00	; 0
   A32E                    2916 __xinit__v_frame_c:
   A32E 00                 2917 	.db #0x00	; 0
   A32F                    2918 __xinit__v_cycle_c:
   A32F 00 00              2919 	.dw #0x0000
   A331                    2920 __xinit__v_edge_scrub_idx:
   A331 00                 2921 	.db #0x00	; 0
                           2922 	.area _CABS (ABS)
