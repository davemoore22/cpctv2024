                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module game
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _c_can_continue
                             12 	.globl _c_scr_stop
                             13 	.globl _c_scr_start
                             14 	.globl _h_enter_start
                             15 	.globl _h_insert
                             16 	.globl _h_stop
                             17 	.globl _b_scr_stop
                             18 	.globl _b_scr_start
                             19 	.globl _v_scrub_grid_edges_slice
                             20 	.globl _v_draw_launch
                             21 	.globl _v_draw_player_bb
                             22 	.globl _v_draw_grid
                             23 	.globl _v_init_sprites
                             24 	.globl _v_draw_box
                             25 	.globl _v_draw_bolts
                             26 	.globl _v_draw_enemies
                             27 	.globl _v_draw_player
                             28 	.globl _v_print_n
                             29 	.globl _v_print
                             30 	.globl _v_print_c
                             31 	.globl _v_wipe_scr
                             32 	.globl _v_clr_scr
                             33 	.globl _v_reset_pal
                             34 	.globl _v_blk_scr
                             35 	.globl _u_check_collide
                             36 	.globl _u_power_2
                             37 	.globl _u_bounds_delta_check
                             38 	.globl _u_bounds_check
                             39 	.globl _u_get_xy
                             40 	.globl _u_get_delta
                             41 	.globl _u_reset_clock
                             42 	.globl _u_clear_input
                             43 	.globl _u_clock_interrupt
                             44 	.globl _u_get_width
                             45 	.globl _u_wait
                             46 	.globl _u_wait_for_key
                             47 	.globl _StopMusic
                             48 	.globl _PlaySound
                             49 	.globl _PlaySFX
                             50 	.globl _PlayMusic
                             51 	.globl _InitSound
                             52 	.globl _cpct_setPALColour
                             53 	.globl _cpct_isAnyKeyPressed
                             54 	.globl _cpct_isKeyPressed
                             55 	.globl _cpct_scanKeyboard_if
                             56 	.globl _cpct_scanKeyboard
                             57 	.globl _cpct_memset
                             58 	.globl _cpct_removeInterruptHandler
                             59 	.globl _cpct_setInterruptHandler
                             60 	.globl _g_bolt_count
                             61 	.globl _g_frame_c
                             62 	.globl _g_int_idx
                             63 	.globl _g_current_score
                             64 	.globl _g_controls
                             65 	.globl _g_hiscores
                             66 	.globl _g_player
                             67 	.globl _g_lives_left
                             68 	.globl _g_current_round
                             69 	.globl _g_current_level
                             70 	.globl _g_pods_left
                             71 	.globl _g_level
                             72 	.globl _g_bolts
                             73 	.globl _g_enemies
                             74 	.globl _g_music_sfx
                             75 	.globl _g_setup
                             76 	.globl _g_start
                             77 	.globl _g_stop
                             78 ;--------------------------------------------------------
                             79 ; special function registers
                             80 ;--------------------------------------------------------
                             81 ;--------------------------------------------------------
                             82 ; ram data
                             83 ;--------------------------------------------------------
                             84 	.area _DATA
   9DEA                      85 _g_music_sfx::
   9DEA                      86 	.ds 1
   9DEB                      87 _g_enemies::
   9DEB                      88 	.ds 32
   9E0B                      89 _g_bolts::
   9E0B                      90 	.ds 56
   9E43                      91 _g_level::
   9E43                      92 	.ds 425
   9FEC                      93 _g_pods_left::
   9FEC                      94 	.ds 1
   9FED                      95 _g_current_level::
   9FED                      96 	.ds 1
   9FEE                      97 _g_current_round::
   9FEE                      98 	.ds 1
   9FEF                      99 _g_lives_left::
   9FEF                     100 	.ds 1
   9FF0                     101 _g_player::
   9FF0                     102 	.ds 10
   9FFA                     103 _g_hiscores::
   9FFA                     104 	.ds 90
   A054                     105 _g_controls::
   A054                     106 	.ds 18
   A066                     107 _g_current_score::
   A066                     108 	.ds 4
   A06A                     109 _b_score:
   A06A                     110 	.ds 4
   A06E                     111 _r_px:
   A06E                     112 	.ds 1
   A06F                     113 _r_py:
   A06F                     114 	.ds 1
                            115 ;--------------------------------------------------------
                            116 ; ram data
                            117 ;--------------------------------------------------------
                            118 	.area _INITIALIZED
   A28C                     119 _g_int_idx::
   A28C                     120 	.ds 1
   A28D                     121 _g_frame_c::
   A28D                     122 	.ds 1
   A28E                     123 _g_bolt_count::
   A28E                     124 	.ds 1
                            125 ;--------------------------------------------------------
                            126 ; absolute external ram data
                            127 ;--------------------------------------------------------
                            128 	.area _DABS (ABS)
                            129 ;--------------------------------------------------------
                            130 ; global & static initialisations
                            131 ;--------------------------------------------------------
                            132 	.area _HOME
                            133 	.area _GSINIT
                            134 	.area _GSFINAL
                            135 	.area _GSINIT
                            136 ;--------------------------------------------------------
                            137 ; Home
                            138 ;--------------------------------------------------------
                            139 	.area _HOME
                            140 	.area _HOME
                            141 ;--------------------------------------------------------
                            142 ; code
                            143 ;--------------------------------------------------------
                            144 	.area _CODE
                            145 ;src/game.c:63: void g_setup(void) {
                            146 ;	---------------------------------
                            147 ; Function g_setup
                            148 ; ---------------------------------
   021A                     149 _g_setup::
                            150 ;src/game.c:66: g_music_sfx = true;
   021A 21 EA 9D      [10]  151 	ld	hl,#_g_music_sfx + 0
   021D 36 01         [10]  152 	ld	(hl), #0x01
                            153 ;src/game.c:69: g_controls[KEY_UP] = Key_Q;
   021F 21 08 08      [10]  154 	ld	hl, #0x0808
   0222 22 54 A0      [16]  155 	ld	(_g_controls), hl
                            156 ;src/game.c:70: g_controls[KEY_DOWN] = Key_A;
   0225 26 20         [ 7]  157 	ld	h, #0x20
   0227 22 56 A0      [16]  158 	ld	((_g_controls + 0x0002)), hl
                            159 ;src/game.c:71: g_controls[KEY_LEFT] = Key_O;
   022A 21 04 04      [10]  160 	ld	hl, #0x0404
   022D 22 58 A0      [16]  161 	ld	((_g_controls + 0x0004)), hl
                            162 ;src/game.c:72: g_controls[KEY_RIGHT] = Key_P;
   0230 21 03 08      [10]  163 	ld	hl, #0x0803
   0233 22 5A A0      [16]  164 	ld	((_g_controls + 0x0006)), hl
                            165 ;src/game.c:73: g_controls[KEY_PAUSE] = Key_H;
   0236 21 05 10      [10]  166 	ld	hl, #0x1005
   0239 22 5C A0      [16]  167 	ld	((_g_controls + 0x0008)), hl
                            168 ;src/game.c:74: g_controls[JOY_UP] = Joy0_Up;
   023C 21 09 01      [10]  169 	ld	hl, #0x0109
   023F 22 5E A0      [16]  170 	ld	((_g_controls + 0x000a)), hl
                            171 ;src/game.c:75: g_controls[JOY_DOWN] = Joy0_Down;
   0242 26 02         [ 7]  172 	ld	h, #0x02
   0244 22 60 A0      [16]  173 	ld	((_g_controls + 0x000c)), hl
                            174 ;src/game.c:76: g_controls[JOY_LEFT] = Joy0_Left;
   0247 26 04         [ 7]  175 	ld	h, #0x04
   0249 22 62 A0      [16]  176 	ld	((_g_controls + 0x000e)), hl
                            177 ;src/game.c:77: g_controls[JOY_RIGHT] = Joy0_Right;
   024C 26 08         [ 7]  178 	ld	h, #0x08
   024E 22 64 A0      [16]  179 	ld	((_g_controls + 0x0010)), hl
                            180 ;src/game.c:83: h_insert("DSM", 10, 0);
   0251 AF            [ 4]  181 	xor	a, a
   0252 F5            [11]  182 	push	af
   0253 33            [ 6]  183 	inc	sp
   0254 21 00 00      [10]  184 	ld	hl, #0x0000
   0257 E5            [11]  185 	push	hl
   0258 21 0A 00      [10]  186 	ld	hl, #0x000a
   025B E5            [11]  187 	push	hl
   025C 21 49 03      [10]  188 	ld	hl, #___str_0
   025F E5            [11]  189 	push	hl
   0260 CD AF 1E      [17]  190 	call	_h_insert
   0263 21 07 00      [10]  191 	ld	hl, #7
   0266 39            [11]  192 	add	hl, sp
   0267 F9            [ 6]  193 	ld	sp, hl
                            194 ;src/game.c:84: h_insert("DSM", 100, 1);
   0268 3E 01         [ 7]  195 	ld	a, #0x01
   026A F5            [11]  196 	push	af
   026B 33            [ 6]  197 	inc	sp
   026C 21 00 00      [10]  198 	ld	hl, #0x0000
   026F E5            [11]  199 	push	hl
   0270 21 64 00      [10]  200 	ld	hl, #0x0064
   0273 E5            [11]  201 	push	hl
   0274 21 49 03      [10]  202 	ld	hl, #___str_0
   0277 E5            [11]  203 	push	hl
   0278 CD AF 1E      [17]  204 	call	_h_insert
   027B 21 07 00      [10]  205 	ld	hl, #7
   027E 39            [11]  206 	add	hl, sp
   027F F9            [ 6]  207 	ld	sp, hl
                            208 ;src/game.c:85: h_insert("DSM", 1000, 2);
   0280 3E 02         [ 7]  209 	ld	a, #0x02
   0282 F5            [11]  210 	push	af
   0283 33            [ 6]  211 	inc	sp
   0284 21 00 00      [10]  212 	ld	hl, #0x0000
   0287 E5            [11]  213 	push	hl
   0288 21 E8 03      [10]  214 	ld	hl, #0x03e8
   028B E5            [11]  215 	push	hl
   028C 21 49 03      [10]  216 	ld	hl, #___str_0
   028F E5            [11]  217 	push	hl
   0290 CD AF 1E      [17]  218 	call	_h_insert
   0293 21 07 00      [10]  219 	ld	hl, #7
   0296 39            [11]  220 	add	hl, sp
   0297 F9            [ 6]  221 	ld	sp, hl
                            222 ;src/game.c:86: h_insert("DSM", 10000, 3);
   0298 3E 03         [ 7]  223 	ld	a, #0x03
   029A F5            [11]  224 	push	af
   029B 33            [ 6]  225 	inc	sp
   029C 21 00 00      [10]  226 	ld	hl, #0x0000
   029F E5            [11]  227 	push	hl
   02A0 21 10 27      [10]  228 	ld	hl, #0x2710
   02A3 E5            [11]  229 	push	hl
   02A4 21 49 03      [10]  230 	ld	hl, #___str_0
   02A7 E5            [11]  231 	push	hl
   02A8 CD AF 1E      [17]  232 	call	_h_insert
   02AB 21 07 00      [10]  233 	ld	hl, #7
   02AE 39            [11]  234 	add	hl, sp
   02AF F9            [ 6]  235 	ld	sp, hl
                            236 ;src/game.c:87: h_insert("DSM", 20000, 4);
   02B0 3E 04         [ 7]  237 	ld	a, #0x04
   02B2 F5            [11]  238 	push	af
   02B3 33            [ 6]  239 	inc	sp
   02B4 21 00 00      [10]  240 	ld	hl, #0x0000
   02B7 E5            [11]  241 	push	hl
   02B8 21 20 4E      [10]  242 	ld	hl, #0x4e20
   02BB E5            [11]  243 	push	hl
   02BC 21 49 03      [10]  244 	ld	hl, #___str_0
   02BF E5            [11]  245 	push	hl
   02C0 CD AF 1E      [17]  246 	call	_h_insert
   02C3 21 07 00      [10]  247 	ld	hl, #7
   02C6 39            [11]  248 	add	hl, sp
   02C7 F9            [ 6]  249 	ld	sp, hl
                            250 ;src/game.c:88: h_insert("DSM", 30000, 5);
   02C8 3E 05         [ 7]  251 	ld	a, #0x05
   02CA F5            [11]  252 	push	af
   02CB 33            [ 6]  253 	inc	sp
   02CC 21 00 00      [10]  254 	ld	hl, #0x0000
   02CF E5            [11]  255 	push	hl
   02D0 21 30 75      [10]  256 	ld	hl, #0x7530
   02D3 E5            [11]  257 	push	hl
   02D4 21 49 03      [10]  258 	ld	hl, #___str_0
   02D7 E5            [11]  259 	push	hl
   02D8 CD AF 1E      [17]  260 	call	_h_insert
   02DB 21 07 00      [10]  261 	ld	hl, #7
   02DE 39            [11]  262 	add	hl, sp
   02DF F9            [ 6]  263 	ld	sp, hl
                            264 ;src/game.c:89: h_insert("DSM", 40000, 6);
   02E0 3E 06         [ 7]  265 	ld	a, #0x06
   02E2 F5            [11]  266 	push	af
   02E3 33            [ 6]  267 	inc	sp
   02E4 21 00 00      [10]  268 	ld	hl, #0x0000
   02E7 E5            [11]  269 	push	hl
   02E8 21 40 9C      [10]  270 	ld	hl, #0x9c40
   02EB E5            [11]  271 	push	hl
   02EC 21 49 03      [10]  272 	ld	hl, #___str_0
   02EF E5            [11]  273 	push	hl
   02F0 CD AF 1E      [17]  274 	call	_h_insert
   02F3 21 07 00      [10]  275 	ld	hl, #7
   02F6 39            [11]  276 	add	hl, sp
   02F7 F9            [ 6]  277 	ld	sp, hl
                            278 ;src/game.c:90: h_insert("DSM", 50000, 7);
   02F8 3E 07         [ 7]  279 	ld	a, #0x07
   02FA F5            [11]  280 	push	af
   02FB 33            [ 6]  281 	inc	sp
   02FC 21 00 00      [10]  282 	ld	hl, #0x0000
   02FF E5            [11]  283 	push	hl
   0300 21 50 C3      [10]  284 	ld	hl, #0xc350
   0303 E5            [11]  285 	push	hl
   0304 21 49 03      [10]  286 	ld	hl, #___str_0
   0307 E5            [11]  287 	push	hl
   0308 CD AF 1E      [17]  288 	call	_h_insert
   030B 21 07 00      [10]  289 	ld	hl, #7
   030E 39            [11]  290 	add	hl, sp
   030F F9            [ 6]  291 	ld	sp, hl
                            292 ;src/game.c:91: h_insert("DSM", 100000, 8);
   0310 3E 08         [ 7]  293 	ld	a, #0x08
   0312 F5            [11]  294 	push	af
   0313 33            [ 6]  295 	inc	sp
   0314 21 01 00      [10]  296 	ld	hl, #0x0001
   0317 E5            [11]  297 	push	hl
   0318 21 A0 86      [10]  298 	ld	hl, #0x86a0
   031B E5            [11]  299 	push	hl
   031C 21 49 03      [10]  300 	ld	hl, #___str_0
   031F E5            [11]  301 	push	hl
   0320 CD AF 1E      [17]  302 	call	_h_insert
   0323 21 07 00      [10]  303 	ld	hl, #7
   0326 39            [11]  304 	add	hl, sp
   0327 F9            [ 6]  305 	ld	sp, hl
                            306 ;src/game.c:92: h_insert("DSM", 250000, 9);
   0328 3E 09         [ 7]  307 	ld	a, #0x09
   032A F5            [11]  308 	push	af
   032B 33            [ 6]  309 	inc	sp
   032C 21 03 00      [10]  310 	ld	hl, #0x0003
   032F E5            [11]  311 	push	hl
   0330 21 90 D0      [10]  312 	ld	hl, #0xd090
   0333 E5            [11]  313 	push	hl
   0334 21 49 03      [10]  314 	ld	hl, #___str_0
   0337 E5            [11]  315 	push	hl
   0338 CD AF 1E      [17]  316 	call	_h_insert
   033B 21 07 00      [10]  317 	ld	hl, #7
   033E 39            [11]  318 	add	hl, sp
   033F F9            [ 6]  319 	ld	sp, hl
   0340 C9            [10]  320 	ret
   0341                     321 _hud_loc:
   0341 00                  322 	.db #0x00	; 0
   0342 00                  323 	.db #0x00	; 0
   0343                     324 _player_st:
   0343 0C                  325 	.db #0x0c	; 12
   0344 08                  326 	.db #0x08	; 8
   0345                     327 _sc_sz:
   0345 0D                  328 	.db #0x0d	; 13
   0346 0B                  329 	.db #0x0b	; 11
   0347                     330 _pa_sz:
   0347 0D                  331 	.db #0x0d	; 13
   0348 05                  332 	.db #0x05	; 5
   0349                     333 ___str_0:
   0349 44 53 4D            334 	.ascii "DSM"
   034C 00                  335 	.db 0x00
                            336 ;src/game.c:96: void g_start(void) {
                            337 ;	---------------------------------
                            338 ; Function g_start
                            339 ; ---------------------------------
   034D                     340 _g_start::
   034D 3B            [ 6]  341 	dec	sp
                            342 ;src/game.c:98: bool game_over = false, lvl_complete = false, vic_cont;
   034E FD 21 00 00   [14]  343 	ld	iy, #0
   0352 FD 39         [15]  344 	add	iy, sp
   0354 FD 36 00 00   [19]  345 	ld	0 (iy), #0x00
                            346 ;src/game.c:101: g_current_level = 1;
   0358 21 ED 9F      [10]  347 	ld	hl,#_g_current_level + 0
   035B 36 01         [10]  348 	ld	(hl), #0x01
                            349 ;src/game.c:102: g_current_round = 1;
   035D 21 EE 9F      [10]  350 	ld	hl,#_g_current_round + 0
   0360 36 01         [10]  351 	ld	(hl), #0x01
                            352 ;src/game.c:103: g_lives_left = 5;
   0362 21 EF 9F      [10]  353 	ld	hl,#_g_lives_left + 0
   0365 36 05         [10]  354 	ld	(hl), #0x05
                            355 ;src/game.c:104: g_current_score = 0;
   0367 AF            [ 4]  356 	xor	a, a
   0368 FD 21 66 A0   [14]  357 	ld	iy, #_g_current_score
   036C FD 77 00      [19]  358 	ld	0 (iy), a
   036F FD 77 01      [19]  359 	ld	1 (iy), a
   0372 FD 77 02      [19]  360 	ld	2 (iy), a
   0375 FD 77 03      [19]  361 	ld	3 (iy), a
                            362 ;src/game.c:107: while (!game_over) {
   0378                     363 00115$:
   0378 21 00 00      [10]  364 	ld	hl, #0+0
   037B 39            [11]  365 	add	hl, sp
   037C CB 46         [12]  366 	bit	0, (hl)
   037E C2 52 04      [10]  367 	jp	NZ, 00118$
                            368 ;src/game.c:111: b_scr_start(SCR_GET_READY);
   0381 AF            [ 4]  369 	xor	a, a
   0382 F5            [11]  370 	push	af
   0383 33            [ 6]  371 	inc	sp
   0384 CD 40 00      [17]  372 	call	_b_scr_start
   0387 33            [ 6]  373 	inc	sp
                            374 ;src/game.c:113: b_scr_stop();
   0388 CD 05 02      [17]  375 	call	_b_scr_stop
                            376 ;src/game.c:116: v_blk_scr();
   038B CD 4B 32      [17]  377 	call	_v_blk_scr
                            378 ;src/game.c:117: v_clr_scr();
   038E CD CB 32      [17]  379 	call	_v_clr_scr
                            380 ;src/game.c:120: g_load_level();
   0391 CD 68 04      [17]  381 	call	_g_load_level
                            382 ;src/game.c:121: g_reset_enemies();
   0394 CD 9B 0E      [17]  383 	call	_g_reset_enemies
                            384 ;src/game.c:124: g_reset_timers();
   0397 CD 4D 19      [17]  385 	call	_g_reset_timers
                            386 ;src/game.c:127: InitSound();
   039A CD BD 68      [17]  387 	call	_InitSound
                            388 ;src/game.c:128: PlayMusic(0);
   039D AF            [ 4]  389 	xor	a, a
   039E F5            [11]  390 	push	af
   039F 33            [ 6]  391 	inc	sp
   03A0 CD 0D 69      [17]  392 	call	_PlayMusic
   03A3 33            [ 6]  393 	inc	sp
                            394 ;src/game.c:129: cpct_setInterruptHandler(g_interrupt);
   03A4 21 FA 18      [10]  395 	ld	hl, #_g_interrupt
   03A7 CD 81 92      [17]  396 	call	_cpct_setInterruptHandler
                            397 ;src/game.c:131: u_reset_clock();
   03AA CD 77 2F      [17]  398 	call	_u_reset_clock
                            399 ;src/game.c:132: v_reset_pal();
   03AD CD 06 34      [17]  400 	call	_v_reset_pal
                            401 ;src/game.c:134: g_clock_on = true;
   03B0 21 84 A0      [10]  402 	ld	hl,#_g_clock_on + 0
   03B3 36 01         [10]  403 	ld	(hl), #0x01
                            404 ;src/game.c:137: lvl_complete = g_play_level();
   03B5 CD 11 0A      [17]  405 	call	_g_play_level
   03B8 4D            [ 4]  406 	ld	c, l
                            407 ;src/game.c:140: if (lvl_complete && (g_current_round == 1) && (g_current_level == 8)) {
   03B9 CB 45         [ 8]  408 	bit	0, l
   03BB 28 2B         [12]  409 	jr	Z,00104$
   03BD 3A EE 9F      [13]  410 	ld	a,(#_g_current_round + 0)
   03C0 3D            [ 4]  411 	dec	a
   03C1 20 25         [12]  412 	jr	NZ,00104$
   03C3 3A ED 9F      [13]  413 	ld	a,(#_g_current_level + 0)
   03C6 D6 08         [ 7]  414 	sub	a, #0x08
   03C8 20 1E         [12]  415 	jr	NZ,00104$
                            416 ;src/game.c:142: c_scr_start();
   03CA CD 83 28      [17]  417 	call	_c_scr_start
                            418 ;src/game.c:143: vic_cont = c_can_continue();
   03CD CD 6D 2A      [17]  419 	call	_c_can_continue
                            420 ;src/game.c:144: if (!vic_cont) {
   03D0 CB 45         [ 8]  421 	bit	0, l
   03D2 20 0F         [12]  422 	jr	NZ,00102$
                            423 ;src/game.c:145: game_over = true;
   03D4 FD 21 00 00   [14]  424 	ld	iy, #0
   03D8 FD 39         [15]  425 	add	iy, sp
   03DA FD 36 00 01   [19]  426 	ld	0 (iy), #0x01
                            427 ;src/game.c:146: g_lives_left = 0;
   03DE 21 EF 9F      [10]  428 	ld	hl,#_g_lives_left + 0
   03E1 36 00         [10]  429 	ld	(hl), #0x00
                            430 ;src/game.c:147: lvl_complete = false;
   03E3                     431 00102$:
                            432 ;src/game.c:149: c_scr_stop();
   03E3 CD 8A 2A      [17]  433 	call	_c_scr_stop
                            434 ;src/game.c:150: lvl_complete = true;
   03E6 0E 01         [ 7]  435 	ld	c, #0x01
   03E8                     436 00104$:
                            437 ;src/game.c:154: g_clock_on = false;
   03E8 21 84 A0      [10]  438 	ld	hl,#_g_clock_on + 0
   03EB 36 00         [10]  439 	ld	(hl), #0x00
                            440 ;src/game.c:155: g_stop();
   03ED C5            [11]  441 	push	bc
   03EE CD 54 04      [17]  442 	call	_g_stop
   03F1 C1            [10]  443 	pop	bc
                            444 ;src/game.c:157: if (lvl_complete) {
   03F2 CB 41         [ 8]  445 	bit	0, c
   03F4 28 1F         [12]  446 	jr	Z,00113$
                            447 ;src/game.c:160: ++g_current_level;
   03F6 FD 21 ED 9F   [14]  448 	ld	iy, #_g_current_level
   03FA FD 34 00      [23]  449 	inc	0 (iy)
                            450 ;src/game.c:161: if (g_current_level > 8) {
   03FD 3E 08         [ 7]  451 	ld	a, #0x08
   03FF FD 96 00      [19]  452 	sub	a, 0 (iy)
   0402 D2 78 03      [10]  453 	jp	NC, 00115$
                            454 ;src/game.c:162: ++g_current_round;
   0405 21 EE 9F      [10]  455 	ld	hl, #_g_current_round+0
   0408 34            [11]  456 	inc	(hl)
                            457 ;src/game.c:163: g_current_level = 1;
   0409 21 ED 9F      [10]  458 	ld	hl,#_g_current_level + 0
   040C 36 01         [10]  459 	ld	(hl), #0x01
                            460 ;src/game.c:164: ++g_lives_left;
   040E 21 EF 9F      [10]  461 	ld	hl, #_g_lives_left+0
   0411 34            [11]  462 	inc	(hl)
   0412 C3 78 03      [10]  463 	jp	00115$
   0415                     464 00113$:
                            465 ;src/game.c:169: if (g_lives_left < 1) {
   0415 3A EF 9F      [13]  466 	ld	a,(#_g_lives_left + 0)
   0418 D6 01         [ 7]  467 	sub	a, #0x01
   041A 30 21         [12]  468 	jr	NC,00110$
                            469 ;src/game.c:172: g_stop();
   041C CD 54 04      [17]  470 	call	_g_stop
                            471 ;src/game.c:173: b_scr_start(SCR_GAME_OVER);
   041F 3E 01         [ 7]  472 	ld	a, #0x01
   0421 F5            [11]  473 	push	af
   0422 33            [ 6]  474 	inc	sp
   0423 CD 40 00      [17]  475 	call	_b_scr_start
   0426 33            [ 6]  476 	inc	sp
                            477 ;src/game.c:174: b_scr_stop();
   0427 CD 05 02      [17]  478 	call	_b_scr_stop
                            479 ;src/game.c:175: h_enter_start();
   042A CD BC 1C      [17]  480 	call	_h_enter_start
                            481 ;src/game.c:176: h_stop();
   042D CD 9B 1E      [17]  482 	call	_h_stop
                            483 ;src/game.c:178: game_over = true;
   0430 FD 21 00 00   [14]  484 	ld	iy, #0
   0434 FD 39         [15]  485 	add	iy, sp
   0436 FD 36 00 01   [19]  486 	ld	0 (iy), #0x01
   043A C3 78 03      [10]  487 	jp	00115$
   043D                     488 00110$:
                            489 ;src/game.c:180: v_wipe_scr(true);
   043D 3E 01         [ 7]  490 	ld	a, #0x01
   043F F5            [11]  491 	push	af
   0440 33            [ 6]  492 	inc	sp
   0441 CD 74 32      [17]  493 	call	_v_wipe_scr
   0444 33            [ 6]  494 	inc	sp
                            495 ;src/game.c:181: cpct_removeInterruptHandler();
   0445 CD 85 8C      [17]  496 	call	_cpct_removeInterruptHandler
                            497 ;src/game.c:182: g_reset_timers();
   0448 CD 4D 19      [17]  498 	call	_g_reset_timers
                            499 ;src/game.c:183: --g_lives_left;
   044B 21 EF 9F      [10]  500 	ld	hl, #_g_lives_left+0
   044E 35            [11]  501 	dec	(hl)
   044F C3 78 03      [10]  502 	jp	00115$
   0452                     503 00118$:
   0452 33            [ 6]  504 	inc	sp
   0453 C9            [10]  505 	ret
                            506 ;src/game.c:190: void g_stop(void) {
                            507 ;	---------------------------------
                            508 ; Function g_stop
                            509 ; ---------------------------------
   0454                     510 _g_stop::
                            511 ;src/game.c:192: v_wipe_scr(true);
   0454 3E 01         [ 7]  512 	ld	a, #0x01
   0456 F5            [11]  513 	push	af
   0457 33            [ 6]  514 	inc	sp
   0458 CD 74 32      [17]  515 	call	_v_wipe_scr
   045B 33            [ 6]  516 	inc	sp
                            517 ;src/game.c:193: v_blk_scr();
   045C CD 4B 32      [17]  518 	call	_v_blk_scr
                            519 ;src/game.c:194: v_clr_scr();
   045F CD CB 32      [17]  520 	call	_v_clr_scr
                            521 ;src/game.c:195: cpct_removeInterruptHandler();
   0462 CD 85 8C      [17]  522 	call	_cpct_removeInterruptHandler
                            523 ;src/game.c:196: StopMusic();
   0465 C3 4F 69      [10]  524 	jp  _StopMusic
                            525 ;src/game.c:200: static void g_load_level(void) {
                            526 ;	---------------------------------
                            527 ; Function g_load_level
                            528 ; ---------------------------------
   0468                     529 _g_load_level:
   0468 DD E5         [15]  530 	push	ix
   046A DD 21 00 00   [14]  531 	ld	ix,#0
   046E DD 39         [15]  532 	add	ix,sp
   0470 21 FA FF      [10]  533 	ld	hl, #-6
   0473 39            [11]  534 	add	hl, sp
   0474 F9            [ 6]  535 	ld	sp, hl
                            536 ;src/game.c:204: u8 count = 0;
   0475 0E 00         [ 7]  537 	ld	c, #0x00
                            538 ;src/game.c:205: u16 idx = 0;
   0477 DD 36 FB 00   [19]  539 	ld	-5 (ix), #0x00
   047B DD 36 FC 00   [19]  540 	ld	-4 (ix), #0x00
                            541 ;src/game.c:209: cpct_memset(&g_level, FLAG_GRID, sizeof(g_level));
   047F C5            [11]  542 	push	bc
   0480 21 A9 01      [10]  543 	ld	hl, #0x01a9
   0483 E5            [11]  544 	push	hl
   0484 3E 01         [ 7]  545 	ld	a, #0x01
   0486 F5            [11]  546 	push	af
   0487 33            [ 6]  547 	inc	sp
   0488 21 43 9E      [10]  548 	ld	hl, #_g_level
   048B E5            [11]  549 	push	hl
   048C CD 2E 91      [17]  550 	call	_cpct_memset
   048F C1            [10]  551 	pop	bc
                            552 ;src/game.c:210: byte_p = g_game_grids[g_current_level - 1];
   0490 21 ED 9F      [10]  553 	ld	hl,#_g_current_level + 0
   0493 5E            [ 7]  554 	ld	e, (hl)
   0494 1D            [ 4]  555 	dec	e
   0495 6B            [ 4]  556 	ld	l, e
   0496 26 00         [ 7]  557 	ld	h, #0x00
   0498 29            [11]  558 	add	hl, hl
   0499 11 AD 68      [10]  559 	ld	de, #_g_game_grids
   049C 19            [11]  560 	add	hl, de
   049D 5E            [ 7]  561 	ld	e, (hl)
   049E 23            [ 6]  562 	inc	hl
   049F 56            [ 7]  563 	ld	d, (hl)
                            564 ;src/game.c:213: v_init_sprites(g_current_level);
   04A0 C5            [11]  565 	push	bc
   04A1 D5            [11]  566 	push	de
   04A2 3A ED 9F      [13]  567 	ld	a, (_g_current_level)
   04A5 F5            [11]  568 	push	af
   04A6 33            [ 6]  569 	inc	sp
   04A7 CD 87 3D      [17]  570 	call	_v_init_sprites
   04AA 33            [ 6]  571 	inc	sp
   04AB D1            [10]  572 	pop	de
   04AC C1            [10]  573 	pop	bc
                            574 ;src/game.c:216: for (u8 i = 0; i < 54; i++) {
   04AD DD 36 FA 00   [19]  575 	ld	-6 (ix), #0x00
   04B1                     576 00110$:
   04B1 DD 7E FA      [19]  577 	ld	a, -6 (ix)
   04B4 D6 36         [ 7]  578 	sub	a, #0x36
   04B6 30 5F         [12]  579 	jr	NC,00108$
                            580 ;src/game.c:218: byte = *byte_p;
   04B8 1A            [ 7]  581 	ld	a, (de)
   04B9 DD 77 FD      [19]  582 	ld	-3 (ix), a
                            583 ;src/game.c:220: while (--bit >= 0) {
   04BC DD 7E FB      [19]  584 	ld	a, -5 (ix)
   04BF DD 77 FE      [19]  585 	ld	-2 (ix), a
   04C2 DD 7E FC      [19]  586 	ld	a, -4 (ix)
   04C5 DD 77 FF      [19]  587 	ld	-1 (ix), a
   04C8 06 08         [ 7]  588 	ld	b, #0x08
   04CA                     589 00103$:
   04CA 05            [ 4]  590 	dec	b
   04CB CB 78         [ 8]  591 	bit	7, b
   04CD 20 2A         [12]  592 	jr	NZ,00120$
                            593 ;src/game.c:221: if (byte & u_power_2(bit)) {
   04CF C5            [11]  594 	push	bc
   04D0 D5            [11]  595 	push	de
   04D1 C5            [11]  596 	push	bc
   04D2 33            [ 6]  597 	inc	sp
   04D3 CD B5 2A      [17]  598 	call	_u_power_2
   04D6 33            [ 6]  599 	inc	sp
   04D7 D1            [10]  600 	pop	de
   04D8 C1            [10]  601 	pop	bc
   04D9 DD 7E FD      [19]  602 	ld	a, -3 (ix)
   04DC A5            [ 4]  603 	and	a,l
   04DD 28 10         [12]  604 	jr	Z,00102$
                            605 ;src/game.c:222: g_level[idx] |= FLAG_POD;
   04DF 3E 43         [ 7]  606 	ld	a, #<(_g_level)
   04E1 DD 86 FE      [19]  607 	add	a, -2 (ix)
   04E4 6F            [ 4]  608 	ld	l, a
   04E5 3E 9E         [ 7]  609 	ld	a, #>(_g_level)
   04E7 DD 8E FF      [19]  610 	adc	a, -1 (ix)
   04EA 67            [ 4]  611 	ld	h, a
   04EB CB CE         [15]  612 	set	1, (hl)
   04ED 7E            [ 7]  613 	ld	a, (hl)
                            614 ;src/game.c:223: ++count;
   04EE 0C            [ 4]  615 	inc	c
   04EF                     616 00102$:
                            617 ;src/game.c:225: ++idx;
   04EF DD 34 FE      [23]  618 	inc	-2 (ix)
   04F2 20 D6         [12]  619 	jr	NZ,00103$
   04F4 DD 34 FF      [23]  620 	inc	-1 (ix)
   04F7 18 D1         [12]  621 	jr	00103$
   04F9                     622 00120$:
   04F9 DD 7E FE      [19]  623 	ld	a, -2 (ix)
   04FC DD 77 FB      [19]  624 	ld	-5 (ix), a
   04FF DD 7E FF      [19]  625 	ld	a, -1 (ix)
   0502 DD 77 FC      [19]  626 	ld	-4 (ix), a
                            627 ;src/game.c:227: if (idx > 425)
   0505 3E A9         [ 7]  628 	ld	a, #0xa9
   0507 DD BE FE      [19]  629 	cp	a, -2 (ix)
   050A 3E 01         [ 7]  630 	ld	a, #0x01
   050C DD 9E FF      [19]  631 	sbc	a, -1 (ix)
   050F 38 06         [12]  632 	jr	C,00108$
                            633 ;src/game.c:229: byte_p++;
   0511 13            [ 6]  634 	inc	de
                            635 ;src/game.c:216: for (u8 i = 0; i < 54; i++) {
   0512 DD 34 FA      [23]  636 	inc	-6 (ix)
   0515 18 9A         [12]  637 	jr	00110$
   0517                     638 00108$:
                            639 ;src/game.c:232: g_pods_left = count;
   0517 21 EC 9F      [10]  640 	ld	hl,#_g_pods_left + 0
   051A 71            [ 7]  641 	ld	(hl), c
   051B DD F9         [10]  642 	ld	sp, ix
   051D DD E1         [14]  643 	pop	ix
   051F C9            [10]  644 	ret
                            645 ;src/game.c:236: static void g_draw_HUD(void) {
                            646 ;	---------------------------------
                            647 ; Function g_draw_HUD
                            648 ; ---------------------------------
   0520                     649 _g_draw_HUD:
   0520 DD E5         [15]  650 	push	ix
   0522 DD 21 00 00   [14]  651 	ld	ix,#0
   0526 DD 39         [15]  652 	add	ix,sp
   0528 21 F8 FF      [10]  653 	ld	hl, #-8
   052B 39            [11]  654 	add	hl, sp
   052C F9            [ 6]  655 	ld	sp, hl
                            656 ;src/game.c:241: v_print(g_strings[81], 0, hud_loc.y, FONT_RED);
   052D 21 42 03      [10]  657 	ld	hl, #(_hud_loc + 0x0001) + 0
   0530 46            [ 7]  658 	ld	b, (hl)
   0531 ED 5B F4 69   [20]  659 	ld	de, (#_g_strings + 162)
   0535 AF            [ 4]  660 	xor	a, a
   0536 F5            [11]  661 	push	af
   0537 33            [ 6]  662 	inc	sp
   0538 C5            [11]  663 	push	bc
   0539 33            [ 6]  664 	inc	sp
   053A AF            [ 4]  665 	xor	a, a
   053B F5            [11]  666 	push	af
   053C 33            [ 6]  667 	inc	sp
   053D D5            [11]  668 	push	de
   053E CD 68 33      [17]  669 	call	_v_print
   0541 F1            [10]  670 	pop	af
   0542 F1            [10]  671 	pop	af
   0543 33            [ 6]  672 	inc	sp
                            673 ;src/game.c:242: v_print(g_strings[80], 6, hud_loc.y, FONT_BLUE);
   0544 21 42 03      [10]  674 	ld	hl, #(_hud_loc + 0x0001) + 0
   0547 46            [ 7]  675 	ld	b, (hl)
   0548 ED 5B F2 69   [20]  676 	ld	de, (#(_g_strings + 0x00a0) + 0)
   054C 3E 01         [ 7]  677 	ld	a, #0x01
   054E F5            [11]  678 	push	af
   054F 33            [ 6]  679 	inc	sp
   0550 C5            [11]  680 	push	bc
   0551 33            [ 6]  681 	inc	sp
   0552 3E 06         [ 7]  682 	ld	a, #0x06
   0554 F5            [11]  683 	push	af
   0555 33            [ 6]  684 	inc	sp
   0556 D5            [11]  685 	push	de
   0557 CD 68 33      [17]  686 	call	_v_print
   055A F1            [10]  687 	pop	af
   055B F1            [10]  688 	pop	af
   055C 33            [ 6]  689 	inc	sp
                            690 ;src/game.c:243: g_draw_score();
   055D CD 6C 07      [17]  691 	call	_g_draw_score
                            692 ;src/game.c:246: v_print(g_strings[82], 54, hud_loc.y, FONT_RED);
   0560 21 42 03      [10]  693 	ld	hl, #(_hud_loc + 0x0001) + 0
   0563 46            [ 7]  694 	ld	b, (hl)
   0564 ED 5B F6 69   [20]  695 	ld	de, (#_g_strings + 164)
   0568 AF            [ 4]  696 	xor	a, a
   0569 F5            [11]  697 	push	af
   056A 33            [ 6]  698 	inc	sp
   056B C5            [11]  699 	push	bc
   056C 33            [ 6]  700 	inc	sp
   056D 3E 36         [ 7]  701 	ld	a, #0x36
   056F F5            [11]  702 	push	af
   0570 33            [ 6]  703 	inc	sp
   0571 D5            [11]  704 	push	de
   0572 CD 68 33      [17]  705 	call	_v_print
   0575 F1            [10]  706 	pop	af
   0576 F1            [10]  707 	pop	af
   0577 33            [ 6]  708 	inc	sp
                            709 ;src/game.c:247: v_print(g_strings[80], 60, hud_loc.y, FONT_BLUE);
   0578 21 42 03      [10]  710 	ld	hl, #(_hud_loc + 0x0001) + 0
   057B 46            [ 7]  711 	ld	b, (hl)
   057C ED 5B F2 69   [20]  712 	ld	de, (#(_g_strings + 0x00a0) + 0)
   0580 3E 01         [ 7]  713 	ld	a, #0x01
   0582 F5            [11]  714 	push	af
   0583 33            [ 6]  715 	inc	sp
   0584 C5            [11]  716 	push	bc
   0585 33            [ 6]  717 	inc	sp
   0586 3E 3C         [ 7]  718 	ld	a, #0x3c
   0588 F5            [11]  719 	push	af
   0589 33            [ 6]  720 	inc	sp
   058A D5            [11]  721 	push	de
   058B CD 68 33      [17]  722 	call	_v_print
   058E F1            [10]  723 	pop	af
   058F F1            [10]  724 	pop	af
   0590 33            [ 6]  725 	inc	sp
                            726 ;src/game.c:248: width = u_get_width(g_hiscores[9].score);
   0591 ED 4B 4F A0   [20]  727 	ld	bc, (#(_g_hiscores + 0x0055) + 0)
   0595 2A 51 A0      [16]  728 	ld	hl, (#(_g_hiscores + 0x0055) + 2)
   0598 E5            [11]  729 	push	hl
   0599 C5            [11]  730 	push	bc
   059A CD F5 2A      [17]  731 	call	_u_get_width
   059D F1            [10]  732 	pop	af
   059E F1            [10]  733 	pop	af
   059F 4D            [ 4]  734 	ld	c, l
                            735 ;src/game.c:249: v_print_n(g_hiscores[9].score, 60 + (20 - (width * 2)), hud_loc.y, FONT_BLUE);
   05A0 21 42 03      [10]  736 	ld	hl, #(_hud_loc + 0x0001) + 0
   05A3 46            [ 7]  737 	ld	b, (hl)
   05A4 CB 21         [ 8]  738 	sla	c
   05A6 3E 50         [ 7]  739 	ld	a, #0x50
   05A8 91            [ 4]  740 	sub	a, c
   05A9 4F            [ 4]  741 	ld	c, a
   05AA ED 5B 4F A0   [20]  742 	ld	de, (#(_g_hiscores + 0x0055) + 0)
   05AE 2A 51 A0      [16]  743 	ld	hl, (#(_g_hiscores + 0x0055) + 2)
   05B1 DD 73 F8      [19]  744 	ld	-8 (ix), e
   05B4 DD 72 F9      [19]  745 	ld	-7 (ix), d
   05B7 DD 75 FA      [19]  746 	ld	-6 (ix), l
   05BA DD 74 FB      [19]  747 	ld	-5 (ix), h
   05BD DD 36 FC 00   [19]  748 	ld	-4 (ix), #0x00
   05C1 DD 36 FD 00   [19]  749 	ld	-3 (ix), #0x00
   05C5 DD 36 FE 00   [19]  750 	ld	-2 (ix), #0x00
   05C9 DD 36 FF 00   [19]  751 	ld	-1 (ix), #0x00
   05CD 3E 01         [ 7]  752 	ld	a, #0x01
   05CF F5            [11]  753 	push	af
   05D0 33            [ 6]  754 	inc	sp
   05D1 C5            [11]  755 	push	bc
   05D2 DD 66 FF      [19]  756 	ld	h, -1 (ix)
   05D5 DD 6E FE      [19]  757 	ld	l, -2 (ix)
   05D8 E5            [11]  758 	push	hl
   05D9 DD 66 FD      [19]  759 	ld	h, -3 (ix)
   05DC DD 6E FC      [19]  760 	ld	l, -4 (ix)
   05DF E5            [11]  761 	push	hl
   05E0 DD 66 FB      [19]  762 	ld	h, -5 (ix)
   05E3 DD 6E FA      [19]  763 	ld	l, -6 (ix)
   05E6 E5            [11]  764 	push	hl
   05E7 DD 66 F9      [19]  765 	ld	h, -7 (ix)
   05EA DD 6E F8      [19]  766 	ld	l, -8 (ix)
   05ED E5            [11]  767 	push	hl
   05EE CD 0E 33      [17]  768 	call	_v_print_n
   05F1 21 0B 00      [10]  769 	ld	hl, #11
   05F4 39            [11]  770 	add	hl, sp
   05F5 F9            [ 6]  771 	ld	sp, hl
                            772 ;src/game.c:252: v_print(g_strings[84], 28, hud_loc.y, FONT_RED);
   05F6 21 42 03      [10]  773 	ld	hl, #(_hud_loc + 0x0001) + 0
   05F9 46            [ 7]  774 	ld	b, (hl)
   05FA ED 5B FA 69   [20]  775 	ld	de, (#_g_strings + 168)
   05FE AF            [ 4]  776 	xor	a, a
   05FF F5            [11]  777 	push	af
   0600 33            [ 6]  778 	inc	sp
   0601 C5            [11]  779 	push	bc
   0602 33            [ 6]  780 	inc	sp
   0603 3E 1C         [ 7]  781 	ld	a, #0x1c
   0605 F5            [11]  782 	push	af
   0606 33            [ 6]  783 	inc	sp
   0607 D5            [11]  784 	push	de
   0608 CD 68 33      [17]  785 	call	_v_print
   060B F1            [10]  786 	pop	af
   060C F1            [10]  787 	pop	af
   060D 33            [ 6]  788 	inc	sp
                            789 ;src/game.c:253: v_print_n(g_current_round, 34, hud_loc.y, FONT_BLUE);
   060E 21 42 03      [10]  790 	ld	hl, #(_hud_loc + 0x0001) + 0
   0611 46            [ 7]  791 	ld	b, (hl)
   0612 3A EE 9F      [13]  792 	ld	a,(#_g_current_round + 0)
   0615 DD 77 F8      [19]  793 	ld	-8 (ix), a
   0618 DD 36 F9 00   [19]  794 	ld	-7 (ix), #0x00
   061C DD 36 FA 00   [19]  795 	ld	-6 (ix), #0x00
   0620 DD 36 FB 00   [19]  796 	ld	-5 (ix), #0x00
   0624 DD 36 FC 00   [19]  797 	ld	-4 (ix), #0x00
   0628 DD 36 FD 00   [19]  798 	ld	-3 (ix), #0x00
   062C DD 36 FE 00   [19]  799 	ld	-2 (ix), #0x00
   0630 DD 36 FF 00   [19]  800 	ld	-1 (ix), #0x00
   0634 3E 01         [ 7]  801 	ld	a, #0x01
   0636 F5            [11]  802 	push	af
   0637 33            [ 6]  803 	inc	sp
   0638 C5            [11]  804 	push	bc
   0639 33            [ 6]  805 	inc	sp
   063A 3E 22         [ 7]  806 	ld	a, #0x22
   063C F5            [11]  807 	push	af
   063D 33            [ 6]  808 	inc	sp
   063E DD 66 FF      [19]  809 	ld	h, -1 (ix)
   0641 DD 6E FE      [19]  810 	ld	l, -2 (ix)
   0644 E5            [11]  811 	push	hl
   0645 DD 66 FD      [19]  812 	ld	h, -3 (ix)
   0648 DD 6E FC      [19]  813 	ld	l, -4 (ix)
   064B E5            [11]  814 	push	hl
   064C DD 66 FB      [19]  815 	ld	h, -5 (ix)
   064F DD 6E FA      [19]  816 	ld	l, -6 (ix)
   0652 E5            [11]  817 	push	hl
   0653 DD 66 F9      [19]  818 	ld	h, -7 (ix)
   0656 DD 6E F8      [19]  819 	ld	l, -8 (ix)
   0659 E5            [11]  820 	push	hl
   065A CD 0E 33      [17]  821 	call	_v_print_n
   065D 21 0B 00      [10]  822 	ld	hl, #11
   0660 39            [11]  823 	add	hl, sp
   0661 F9            [ 6]  824 	ld	sp, hl
                            825 ;src/game.c:254: v_print(g_strings[85], 36, hud_loc.y, FONT_BLUE);
   0662 21 42 03      [10]  826 	ld	hl, #(_hud_loc + 0x0001) + 0
   0665 46            [ 7]  827 	ld	b, (hl)
   0666 ED 5B FC 69   [20]  828 	ld	de, (#_g_strings + 170)
   066A 3E 01         [ 7]  829 	ld	a, #0x01
   066C F5            [11]  830 	push	af
   066D 33            [ 6]  831 	inc	sp
   066E C5            [11]  832 	push	bc
   066F 33            [ 6]  833 	inc	sp
   0670 3E 24         [ 7]  834 	ld	a, #0x24
   0672 F5            [11]  835 	push	af
   0673 33            [ 6]  836 	inc	sp
   0674 D5            [11]  837 	push	de
   0675 CD 68 33      [17]  838 	call	_v_print
   0678 F1            [10]  839 	pop	af
   0679 F1            [10]  840 	pop	af
   067A 33            [ 6]  841 	inc	sp
                            842 ;src/game.c:255: v_print_n(g_current_level, 38, hud_loc.y, FONT_BLUE);
   067B 21 42 03      [10]  843 	ld	hl, #(_hud_loc + 0x0001) + 0
   067E 46            [ 7]  844 	ld	b, (hl)
   067F 3A ED 9F      [13]  845 	ld	a,(#_g_current_level + 0)
   0682 DD 77 F8      [19]  846 	ld	-8 (ix), a
   0685 DD 36 F9 00   [19]  847 	ld	-7 (ix), #0x00
   0689 DD 36 FA 00   [19]  848 	ld	-6 (ix), #0x00
   068D DD 36 FB 00   [19]  849 	ld	-5 (ix), #0x00
   0691 DD 36 FC 00   [19]  850 	ld	-4 (ix), #0x00
   0695 DD 36 FD 00   [19]  851 	ld	-3 (ix), #0x00
   0699 DD 36 FE 00   [19]  852 	ld	-2 (ix), #0x00
   069D DD 36 FF 00   [19]  853 	ld	-1 (ix), #0x00
   06A1 3E 01         [ 7]  854 	ld	a, #0x01
   06A3 F5            [11]  855 	push	af
   06A4 33            [ 6]  856 	inc	sp
   06A5 C5            [11]  857 	push	bc
   06A6 33            [ 6]  858 	inc	sp
   06A7 3E 26         [ 7]  859 	ld	a, #0x26
   06A9 F5            [11]  860 	push	af
   06AA 33            [ 6]  861 	inc	sp
   06AB DD 66 FF      [19]  862 	ld	h, -1 (ix)
   06AE DD 6E FE      [19]  863 	ld	l, -2 (ix)
   06B1 E5            [11]  864 	push	hl
   06B2 DD 66 FD      [19]  865 	ld	h, -3 (ix)
   06B5 DD 6E FC      [19]  866 	ld	l, -4 (ix)
   06B8 E5            [11]  867 	push	hl
   06B9 DD 66 FB      [19]  868 	ld	h, -5 (ix)
   06BC DD 6E FA      [19]  869 	ld	l, -6 (ix)
   06BF E5            [11]  870 	push	hl
   06C0 DD 66 F9      [19]  871 	ld	h, -7 (ix)
   06C3 DD 6E F8      [19]  872 	ld	l, -8 (ix)
   06C6 E5            [11]  873 	push	hl
   06C7 CD 0E 33      [17]  874 	call	_v_print_n
   06CA 21 0B 00      [10]  875 	ld	hl, #11
   06CD 39            [11]  876 	add	hl, sp
   06CE F9            [ 6]  877 	ld	sp, hl
                            878 ;src/game.c:258: v_print(g_strings[83], 42, hud_loc.y, FONT_RED);
   06CF 21 42 03      [10]  879 	ld	hl, #(_hud_loc + 0x0001) + 0
   06D2 46            [ 7]  880 	ld	b, (hl)
   06D3 ED 5B F8 69   [20]  881 	ld	de, (#_g_strings + 166)
   06D7 AF            [ 4]  882 	xor	a, a
   06D8 F5            [11]  883 	push	af
   06D9 33            [ 6]  884 	inc	sp
   06DA C5            [11]  885 	push	bc
   06DB 33            [ 6]  886 	inc	sp
   06DC 3E 2A         [ 7]  887 	ld	a, #0x2a
   06DE F5            [11]  888 	push	af
   06DF 33            [ 6]  889 	inc	sp
   06E0 D5            [11]  890 	push	de
   06E1 CD 68 33      [17]  891 	call	_v_print
   06E4 F1            [10]  892 	pop	af
   06E5 F1            [10]  893 	pop	af
   06E6 33            [ 6]  894 	inc	sp
                            895 ;src/game.c:259: v_print(g_strings[86], 48, hud_loc.y, FONT_BLUE);
   06E7 21 42 03      [10]  896 	ld	hl, #(_hud_loc + 0x0001) + 0
   06EA 46            [ 7]  897 	ld	b, (hl)
   06EB ED 5B FE 69   [20]  898 	ld	de, (#_g_strings + 172)
   06EF 3E 01         [ 7]  899 	ld	a, #0x01
   06F1 F5            [11]  900 	push	af
   06F2 33            [ 6]  901 	inc	sp
   06F3 C5            [11]  902 	push	bc
   06F4 33            [ 6]  903 	inc	sp
   06F5 3E 30         [ 7]  904 	ld	a, #0x30
   06F7 F5            [11]  905 	push	af
   06F8 33            [ 6]  906 	inc	sp
   06F9 D5            [11]  907 	push	de
   06FA CD 68 33      [17]  908 	call	_v_print
   06FD F1            [10]  909 	pop	af
   06FE F1            [10]  910 	pop	af
   06FF 33            [ 6]  911 	inc	sp
                            912 ;src/game.c:260: width = u_get_width(g_lives_left);
   0700 21 EF 9F      [10]  913 	ld	hl,#_g_lives_left + 0
   0703 4E            [ 7]  914 	ld	c, (hl)
   0704 06 00         [ 7]  915 	ld	b, #0x00
   0706 11 00 00      [10]  916 	ld	de,#0x0000
   0709 D5            [11]  917 	push	de
   070A C5            [11]  918 	push	bc
   070B CD F5 2A      [17]  919 	call	_u_get_width
   070E F1            [10]  920 	pop	af
   070F F1            [10]  921 	pop	af
   0710 4D            [ 4]  922 	ld	c, l
                            923 ;src/game.c:261: v_print_n(g_lives_left, 48 + (4 - (width * 2)), hud_loc.y, FONT_BLUE);
   0711 21 42 03      [10]  924 	ld	hl, #(_hud_loc + 0x0001) + 0
   0714 46            [ 7]  925 	ld	b, (hl)
   0715 CB 21         [ 8]  926 	sla	c
   0717 3E 34         [ 7]  927 	ld	a, #0x34
   0719 91            [ 4]  928 	sub	a, c
   071A 57            [ 4]  929 	ld	d, a
   071B 3A EF 9F      [13]  930 	ld	a,(#_g_lives_left + 0)
   071E DD 77 F8      [19]  931 	ld	-8 (ix), a
   0721 DD 36 F9 00   [19]  932 	ld	-7 (ix), #0x00
   0725 DD 36 FA 00   [19]  933 	ld	-6 (ix), #0x00
   0729 DD 36 FB 00   [19]  934 	ld	-5 (ix), #0x00
   072D DD 36 FC 00   [19]  935 	ld	-4 (ix), #0x00
   0731 DD 36 FD 00   [19]  936 	ld	-3 (ix), #0x00
   0735 DD 36 FE 00   [19]  937 	ld	-2 (ix), #0x00
   0739 DD 36 FF 00   [19]  938 	ld	-1 (ix), #0x00
   073D 3E 01         [ 7]  939 	ld	a, #0x01
   073F F5            [11]  940 	push	af
   0740 33            [ 6]  941 	inc	sp
   0741 4A            [ 4]  942 	ld	c, d
   0742 C5            [11]  943 	push	bc
   0743 DD 66 FF      [19]  944 	ld	h, -1 (ix)
   0746 DD 6E FE      [19]  945 	ld	l, -2 (ix)
   0749 E5            [11]  946 	push	hl
   074A DD 66 FD      [19]  947 	ld	h, -3 (ix)
   074D DD 6E FC      [19]  948 	ld	l, -4 (ix)
   0750 E5            [11]  949 	push	hl
   0751 DD 66 FB      [19]  950 	ld	h, -5 (ix)
   0754 DD 6E FA      [19]  951 	ld	l, -6 (ix)
   0757 E5            [11]  952 	push	hl
   0758 DD 66 F9      [19]  953 	ld	h, -7 (ix)
   075B DD 6E F8      [19]  954 	ld	l, -8 (ix)
   075E E5            [11]  955 	push	hl
   075F CD 0E 33      [17]  956 	call	_v_print_n
   0762 21 0B 00      [10]  957 	ld	hl, #11
   0765 39            [11]  958 	add	hl, sp
   0766 F9            [ 6]  959 	ld	sp, hl
   0767 DD F9         [10]  960 	ld	sp, ix
   0769 DD E1         [14]  961 	pop	ix
   076B C9            [10]  962 	ret
                            963 ;src/game.c:265: static void g_draw_score() {
                            964 ;	---------------------------------
                            965 ; Function g_draw_score
                            966 ; ---------------------------------
   076C                     967 _g_draw_score:
   076C 21 F8 FF      [10]  968 	ld	hl, #-8
   076F 39            [11]  969 	add	hl, sp
   0770 F9            [ 6]  970 	ld	sp, hl
                            971 ;src/game.c:270: width = u_get_width(g_current_score);
   0771 2A 68 A0      [16]  972 	ld	hl, (_g_current_score + 2)
   0774 E5            [11]  973 	push	hl
   0775 2A 66 A0      [16]  974 	ld	hl, (_g_current_score)
   0778 E5            [11]  975 	push	hl
   0779 CD F5 2A      [17]  976 	call	_u_get_width
   077C F1            [10]  977 	pop	af
   077D F1            [10]  978 	pop	af
   077E 4D            [ 4]  979 	ld	c, l
                            980 ;src/game.c:271: v_print_n(g_current_score, 6 + (20 - (width * 2)), hud_loc.y, FONT_BLUE);
   077F 21 42 03      [10]  981 	ld	hl, #_hud_loc+1
   0782 56            [ 7]  982 	ld	d, (hl)
   0783 CB 21         [ 8]  983 	sla	c
   0785 3E 1A         [ 7]  984 	ld	a, #0x1a
   0787 91            [ 4]  985 	sub	a, c
   0788 47            [ 4]  986 	ld	b, a
   0789 3A 66 A0      [13]  987 	ld	a,(#_g_current_score + 0)
   078C FD 21 00 00   [14]  988 	ld	iy, #0
   0790 FD 39         [15]  989 	add	iy, sp
   0792 FD 77 00      [19]  990 	ld	0 (iy), a
   0795 3A 67 A0      [13]  991 	ld	a,(#_g_current_score + 1)
   0798 FD 21 00 00   [14]  992 	ld	iy, #0
   079C FD 39         [15]  993 	add	iy, sp
   079E FD 77 01      [19]  994 	ld	1 (iy), a
   07A1 3A 68 A0      [13]  995 	ld	a,(#_g_current_score + 2)
   07A4 FD 21 00 00   [14]  996 	ld	iy, #0
   07A8 FD 39         [15]  997 	add	iy, sp
   07AA FD 77 02      [19]  998 	ld	2 (iy), a
   07AD 3A 69 A0      [13]  999 	ld	a,(#_g_current_score + 3)
   07B0 FD 21 00 00   [14] 1000 	ld	iy, #0
   07B4 FD 39         [15] 1001 	add	iy, sp
   07B6 FD 77 03      [19] 1002 	ld	3 (iy), a
   07B9 FD 36 04 00   [19] 1003 	ld	4 (iy), #0x00
   07BD FD 36 05 00   [19] 1004 	ld	5 (iy), #0x00
   07C1 FD 36 06 00   [19] 1005 	ld	6 (iy), #0x00
   07C5 FD 36 07 00   [19] 1006 	ld	7 (iy), #0x00
   07C9 3E 01         [ 7] 1007 	ld	a, #0x01
   07CB F5            [11] 1008 	push	af
   07CC 33            [ 6] 1009 	inc	sp
   07CD 58            [ 4] 1010 	ld	e, b
   07CE D5            [11] 1011 	push	de
   07CF FD 66 07      [19] 1012 	ld	h, 7 (iy)
   07D2 FD 6E 06      [19] 1013 	ld	l, 6 (iy)
   07D5 E5            [11] 1014 	push	hl
   07D6 FD 66 05      [19] 1015 	ld	h, 5 (iy)
   07D9 FD 6E 04      [19] 1016 	ld	l, 4 (iy)
   07DC E5            [11] 1017 	push	hl
   07DD FD 66 03      [19] 1018 	ld	h, 3 (iy)
   07E0 FD 6E 02      [19] 1019 	ld	l, 2 (iy)
   07E3 E5            [11] 1020 	push	hl
   07E4 FD 66 01      [19] 1021 	ld	h, 1 (iy)
   07E7 FD 6E 00      [19] 1022 	ld	l, 0 (iy)
   07EA E5            [11] 1023 	push	hl
   07EB CD 0E 33      [17] 1024 	call	_v_print_n
   07EE 21 0B 00      [10] 1025 	ld	hl, #11
   07F1 39            [11] 1026 	add	hl, sp
   07F2 F9            [ 6] 1027 	ld	sp, hl
   07F3 21 08 00      [10] 1028 	ld	hl, #8
   07F6 39            [11] 1029 	add	hl, sp
   07F7 F9            [ 6] 1030 	ld	sp, hl
   07F8 C9            [10] 1031 	ret
                           1032 ;src/game.c:275: static void g_reset_player(void) {
                           1033 ;	---------------------------------
                           1034 ; Function g_reset_player
                           1035 ; ---------------------------------
   07F9                    1036 _g_reset_player:
                           1037 ;src/game.c:277: g_player.dir = DIR_EAST;
   07F9 21 F6 9F      [10] 1038 	ld	hl, #(_g_player + 0x0006)
   07FC 36 01         [10] 1039 	ld	(hl), #0x01
                           1040 ;src/game.c:278: g_player.x = player_st.x;
   07FE 21 43 03      [10] 1041 	ld	hl, #_player_st+0
   0801 4E            [ 7] 1042 	ld	c, (hl)
   0802 21 F0 9F      [10] 1043 	ld	hl, #_g_player
   0805 71            [ 7] 1044 	ld	(hl), c
                           1045 ;src/game.c:279: g_player.y = player_st.y;
   0806 21 44 03      [10] 1046 	ld	hl, #(_player_st + 0x0001) + 0
   0809 5E            [ 7] 1047 	ld	e, (hl)
   080A 21 F1 9F      [10] 1048 	ld	hl, #(_g_player + 0x0001)
   080D 73            [ 7] 1049 	ld	(hl), e
                           1050 ;src/game.c:280: g_player.px = player_st.x;
   080E 3A 43 03      [13] 1051 	ld	a, (#_player_st + 0)
   0811 32 F2 9F      [13] 1052 	ld	(#(_g_player + 0x0002)),a
                           1053 ;src/game.c:281: g_player.py = player_st.y;
   0814 3A 44 03      [13] 1054 	ld	a, (#(_player_st + 0x0001) + 0)
   0817 32 F3 9F      [13] 1055 	ld	(#(_g_player + 0x0003)),a
                           1056 ;src/game.c:282: g_player.boost = false;
   081A 21 F7 9F      [10] 1057 	ld	hl, #(_g_player + 0x0007)
   081D 36 00         [10] 1058 	ld	(hl), #0x00
                           1059 ;src/game.c:283: g_player.explode = false;
   081F 21 F8 9F      [10] 1060 	ld	hl, #(_g_player + 0x0008)
   0822 36 00         [10] 1061 	ld	(hl), #0x00
                           1062 ;src/game.c:284: g_player.explode_f = 0;
   0824 21 F9 9F      [10] 1063 	ld	hl, #(_g_player + 0x0009)
   0827 36 00         [10] 1064 	ld	(hl), #0x00
                           1065 ;src/game.c:287: g_player.sx = GRID_LOC_X + (g_player.x * GRID_P_W) + ADJ_PLAYER_PX;
   0829 79            [ 4] 1066 	ld	a, c
   082A 87            [ 4] 1067 	add	a, a
   082B 81            [ 4] 1068 	add	a, c
   082C 3C            [ 4] 1069 	inc	a
   082D 32 F4 9F      [13] 1070 	ld	(#(_g_player + 0x0004)),a
                           1071 ;src/game.c:288: g_player.sy = GRID_LOC_Y + (g_player.y * GRID_P_H) + ADJ_PLAYER_PY;
   0830 01 F5 9F      [10] 1072 	ld	bc, #_g_player + 5
   0833 7B            [ 4] 1073 	ld	a, e
   0834 87            [ 4] 1074 	add	a, a
   0835 87            [ 4] 1075 	add	a, a
   0836 83            [ 4] 1076 	add	a, e
   0837 87            [ 4] 1077 	add	a, a
   0838 C6 0E         [ 7] 1078 	add	a, #0x0e
   083A 02            [ 7] 1079 	ld	(bc), a
   083B C9            [10] 1080 	ret
                           1081 ;src/game.c:292: static bool g_check_input_meta(bool *pause, bool *quit, bool *skip,
                           1082 ;	---------------------------------
                           1083 ; Function g_check_input_meta
                           1084 ; ---------------------------------
   083C                    1085 _g_check_input_meta:
   083C DD E5         [15] 1086 	push	ix
   083E DD 21 00 00   [14] 1087 	ld	ix,#0
   0842 DD 39         [15] 1088 	add	ix,sp
   0844 F5            [11] 1089 	push	af
   0845 F5            [11] 1090 	push	af
                           1091 ;src/game.c:295: *pause = false;
   0846 DD 4E 04      [19] 1092 	ld	c,4 (ix)
   0849 DD 46 05      [19] 1093 	ld	b,5 (ix)
   084C AF            [ 4] 1094 	xor	a, a
   084D 02            [ 7] 1095 	ld	(bc), a
                           1096 ;src/game.c:296: *quit = false;
   084E DD 5E 06      [19] 1097 	ld	e,6 (ix)
   0851 DD 56 07      [19] 1098 	ld	d,7 (ix)
   0854 AF            [ 4] 1099 	xor	a, a
   0855 12            [ 7] 1100 	ld	(de), a
                           1101 ;src/game.c:297: *skip = false;
   0856 DD 7E 08      [19] 1102 	ld	a, 8 (ix)
   0859 DD 77 FE      [19] 1103 	ld	-2 (ix), a
   085C DD 7E 09      [19] 1104 	ld	a, 9 (ix)
   085F DD 77 FF      [19] 1105 	ld	-1 (ix), a
   0862 DD 6E FE      [19] 1106 	ld	l,-2 (ix)
   0865 DD 66 FF      [19] 1107 	ld	h,-1 (ix)
   0868 36 00         [10] 1108 	ld	(hl), #0x00
                           1109 ;src/game.c:298: *victory = false;
   086A DD 7E 0A      [19] 1110 	ld	a, 10 (ix)
   086D DD 77 FC      [19] 1111 	ld	-4 (ix), a
   0870 DD 7E 0B      [19] 1112 	ld	a, 11 (ix)
   0873 DD 77 FD      [19] 1113 	ld	-3 (ix), a
   0876 E1            [10] 1114 	pop	hl
   0877 E5            [11] 1115 	push	hl
   0878 36 00         [10] 1116 	ld	(hl), #0x00
                           1117 ;src/game.c:301: if (cpct_isKeyPressed(g_controls[KEY_PAUSE])) {
   087A 2A 5C A0      [16] 1118 	ld	hl, (#(_g_controls + 0x0008) + 0)
   087D C5            [11] 1119 	push	bc
   087E D5            [11] 1120 	push	de
   087F CD 16 8D      [17] 1121 	call	_cpct_isKeyPressed
   0882 D1            [10] 1122 	pop	de
   0883 C1            [10] 1123 	pop	bc
   0884 7D            [ 4] 1124 	ld	a, l
   0885 B7            [ 4] 1125 	or	a, a
   0886 28 07         [12] 1126 	jr	Z,00110$
                           1127 ;src/game.c:302: *pause = true;
   0888 3E 01         [ 7] 1128 	ld	a, #0x01
   088A 02            [ 7] 1129 	ld	(bc), a
                           1130 ;src/game.c:303: return true;
   088B 2E 01         [ 7] 1131 	ld	l, #0x01
   088D 18 3D         [12] 1132 	jr	00112$
   088F                    1133 00110$:
                           1134 ;src/game.c:304: } else if (cpct_isKeyPressed(Key_Esc)) {
   088F D5            [11] 1135 	push	de
   0890 21 08 04      [10] 1136 	ld	hl, #0x0408
   0893 CD 16 8D      [17] 1137 	call	_cpct_isKeyPressed
   0896 D1            [10] 1138 	pop	de
   0897 7D            [ 4] 1139 	ld	a, l
   0898 B7            [ 4] 1140 	or	a, a
   0899 28 07         [12] 1141 	jr	Z,00107$
                           1142 ;src/game.c:305: *quit = true;
   089B 3E 01         [ 7] 1143 	ld	a, #0x01
   089D 12            [ 7] 1144 	ld	(de), a
                           1145 ;src/game.c:306: return true;
   089E 2E 01         [ 7] 1146 	ld	l, #0x01
   08A0 18 2A         [12] 1147 	jr	00112$
   08A2                    1148 00107$:
                           1149 ;src/game.c:307: } else if (cpct_isKeyPressed(Key_C)) {
   08A2 21 07 40      [10] 1150 	ld	hl, #0x4007
   08A5 CD 16 8D      [17] 1151 	call	_cpct_isKeyPressed
   08A8 7D            [ 4] 1152 	ld	a, l
   08A9 B7            [ 4] 1153 	or	a, a
   08AA 28 0C         [12] 1154 	jr	Z,00104$
                           1155 ;src/game.c:308: *skip = true;
   08AC DD 6E FE      [19] 1156 	ld	l,-2 (ix)
   08AF DD 66 FF      [19] 1157 	ld	h,-1 (ix)
   08B2 36 01         [10] 1158 	ld	(hl), #0x01
                           1159 ;src/game.c:309: return true;
   08B4 2E 01         [ 7] 1160 	ld	l, #0x01
   08B6 18 14         [12] 1161 	jr	00112$
   08B8                    1162 00104$:
                           1163 ;src/game.c:310: } else if (cpct_isKeyPressed(Key_Z)) {
   08B8 21 08 80      [10] 1164 	ld	hl, #0x8008
   08BB CD 16 8D      [17] 1165 	call	_cpct_isKeyPressed
   08BE 7D            [ 4] 1166 	ld	a, l
   08BF B7            [ 4] 1167 	or	a, a
   08C0 28 08         [12] 1168 	jr	Z,00108$
                           1169 ;src/game.c:311: *victory = true;
   08C2 E1            [10] 1170 	pop	hl
   08C3 E5            [11] 1171 	push	hl
   08C4 36 01         [10] 1172 	ld	(hl), #0x01
                           1173 ;src/game.c:312: return true;
   08C6 2E 01         [ 7] 1174 	ld	l, #0x01
   08C8 18 02         [12] 1175 	jr	00112$
   08CA                    1176 00108$:
                           1177 ;src/game.c:315: return false;
   08CA 2E 00         [ 7] 1178 	ld	l, #0x00
   08CC                    1179 00112$:
   08CC DD F9         [10] 1180 	ld	sp, ix
   08CE DD E1         [14] 1181 	pop	ix
   08D0 C9            [10] 1182 	ret
                           1183 ;src/game.c:319: static bool g_check_input_movement(bool *moved, bool *rotated, bool *eaten) {
                           1184 ;	---------------------------------
                           1185 ; Function g_check_input_movement
                           1186 ; ---------------------------------
   08D1                    1187 _g_check_input_movement:
   08D1 DD E5         [15] 1188 	push	ix
   08D3 DD 21 00 00   [14] 1189 	ld	ix,#0
   08D7 DD 39         [15] 1190 	add	ix,sp
   08D9 F5            [11] 1191 	push	af
                           1192 ;src/game.c:321: *moved = false;
   08DA DD 4E 04      [19] 1193 	ld	c,4 (ix)
   08DD DD 46 05      [19] 1194 	ld	b,5 (ix)
   08E0 AF            [ 4] 1195 	xor	a, a
   08E1 02            [ 7] 1196 	ld	(bc), a
                           1197 ;src/game.c:322: *rotated = false;
   08E2 DD 5E 06      [19] 1198 	ld	e,6 (ix)
   08E5 DD 56 07      [19] 1199 	ld	d,7 (ix)
   08E8 AF            [ 4] 1200 	xor	a, a
   08E9 12            [ 7] 1201 	ld	(de), a
                           1202 ;src/game.c:323: *eaten = false;
   08EA DD 7E 08      [19] 1203 	ld	a, 8 (ix)
   08ED DD 77 FE      [19] 1204 	ld	-2 (ix), a
   08F0 DD 7E 09      [19] 1205 	ld	a, 9 (ix)
   08F3 DD 77 FF      [19] 1206 	ld	-1 (ix), a
   08F6 E1            [10] 1207 	pop	hl
   08F7 E5            [11] 1208 	push	hl
   08F8 36 00         [10] 1209 	ld	(hl), #0x00
                           1210 ;src/game.c:326: if (cpct_isKeyPressed(g_controls[KEY_LEFT]) ||
   08FA 2A 58 A0      [16] 1211 	ld	hl, (#_g_controls + 4)
   08FD C5            [11] 1212 	push	bc
   08FE D5            [11] 1213 	push	de
   08FF CD 16 8D      [17] 1214 	call	_cpct_isKeyPressed
   0902 D1            [10] 1215 	pop	de
   0903 C1            [10] 1216 	pop	bc
   0904 7D            [ 4] 1217 	ld	a, l
   0905 B7            [ 4] 1218 	or	a, a
   0906 20 0E         [12] 1219 	jr	NZ,00112$
                           1220 ;src/game.c:327: cpct_isKeyPressed(g_controls[JOY_LEFT])) {
   0908 2A 62 A0      [16] 1221 	ld	hl, (#_g_controls + 14)
   090B C5            [11] 1222 	push	bc
   090C D5            [11] 1223 	push	de
   090D CD 16 8D      [17] 1224 	call	_cpct_isKeyPressed
   0910 D1            [10] 1225 	pop	de
   0911 C1            [10] 1226 	pop	bc
   0912 7D            [ 4] 1227 	ld	a, l
   0913 B7            [ 4] 1228 	or	a, a
   0914 28 1A         [12] 1229 	jr	Z,00113$
   0916                    1230 00112$:
                           1231 ;src/game.c:328: *moved = g_move_player(DIR_WEST, rotated);
   0916 C5            [11] 1232 	push	bc
   0917 D5            [11] 1233 	push	de
   0918 3E 03         [ 7] 1234 	ld	a, #0x03
   091A F5            [11] 1235 	push	af
   091B 33            [ 6] 1236 	inc	sp
   091C CD DF 0D      [17] 1237 	call	_g_move_player
   091F F1            [10] 1238 	pop	af
   0920 33            [ 6] 1239 	inc	sp
   0921 7D            [ 4] 1240 	ld	a, l
   0922 C1            [10] 1241 	pop	bc
   0923 02            [ 7] 1242 	ld	(bc), a
                           1243 ;src/game.c:329: *eaten = g_eat_pod();
   0924 CD C1 18      [17] 1244 	call	_g_eat_pod
   0927 4D            [ 4] 1245 	ld	c, l
   0928 E1            [10] 1246 	pop	hl
   0929 E5            [11] 1247 	push	hl
   092A 71            [ 7] 1248 	ld	(hl), c
                           1249 ;src/game.c:330: return true;
   092B 2E 01         [ 7] 1250 	ld	l, #0x01
   092D C3 D0 09      [10] 1251 	jp	00116$
   0930                    1252 00113$:
                           1253 ;src/game.c:331: } else if (cpct_isKeyPressed(g_controls[KEY_RIGHT]) ||
   0930 2A 5A A0      [16] 1254 	ld	hl, (#_g_controls + 6)
   0933 C5            [11] 1255 	push	bc
   0934 D5            [11] 1256 	push	de
   0935 CD 16 8D      [17] 1257 	call	_cpct_isKeyPressed
   0938 D1            [10] 1258 	pop	de
   0939 C1            [10] 1259 	pop	bc
   093A 7D            [ 4] 1260 	ld	a, l
   093B B7            [ 4] 1261 	or	a, a
   093C 20 0E         [12] 1262 	jr	NZ,00108$
                           1263 ;src/game.c:332: cpct_isKeyPressed(g_controls[JOY_RIGHT])) {
   093E 2A 64 A0      [16] 1264 	ld	hl, (#_g_controls + 16)
   0941 C5            [11] 1265 	push	bc
   0942 D5            [11] 1266 	push	de
   0943 CD 16 8D      [17] 1267 	call	_cpct_isKeyPressed
   0946 D1            [10] 1268 	pop	de
   0947 C1            [10] 1269 	pop	bc
   0948 7D            [ 4] 1270 	ld	a, l
   0949 B7            [ 4] 1271 	or	a, a
   094A 28 19         [12] 1272 	jr	Z,00109$
   094C                    1273 00108$:
                           1274 ;src/game.c:333: *moved = g_move_player(DIR_EAST, rotated);
   094C C5            [11] 1275 	push	bc
   094D D5            [11] 1276 	push	de
   094E 3E 01         [ 7] 1277 	ld	a, #0x01
   0950 F5            [11] 1278 	push	af
   0951 33            [ 6] 1279 	inc	sp
   0952 CD DF 0D      [17] 1280 	call	_g_move_player
   0955 F1            [10] 1281 	pop	af
   0956 33            [ 6] 1282 	inc	sp
   0957 7D            [ 4] 1283 	ld	a, l
   0958 C1            [10] 1284 	pop	bc
   0959 02            [ 7] 1285 	ld	(bc), a
                           1286 ;src/game.c:334: *eaten = g_eat_pod();
   095A CD C1 18      [17] 1287 	call	_g_eat_pod
   095D 4D            [ 4] 1288 	ld	c, l
   095E E1            [10] 1289 	pop	hl
   095F E5            [11] 1290 	push	hl
   0960 71            [ 7] 1291 	ld	(hl), c
                           1292 ;src/game.c:335: return true;
   0961 2E 01         [ 7] 1293 	ld	l, #0x01
   0963 18 6B         [12] 1294 	jr	00116$
   0965                    1295 00109$:
                           1296 ;src/game.c:336: } else if (cpct_isKeyPressed(g_controls[KEY_UP]) ||
   0965 2A 54 A0      [16] 1297 	ld	hl, (#_g_controls + 0)
   0968 C5            [11] 1298 	push	bc
   0969 D5            [11] 1299 	push	de
   096A CD 16 8D      [17] 1300 	call	_cpct_isKeyPressed
   096D D1            [10] 1301 	pop	de
   096E C1            [10] 1302 	pop	bc
   096F 7D            [ 4] 1303 	ld	a, l
   0970 B7            [ 4] 1304 	or	a, a
   0971 20 0E         [12] 1305 	jr	NZ,00104$
                           1306 ;src/game.c:337: cpct_isKeyPressed(g_controls[JOY_UP])) {
   0973 2A 5E A0      [16] 1307 	ld	hl, (#_g_controls + 10)
   0976 C5            [11] 1308 	push	bc
   0977 D5            [11] 1309 	push	de
   0978 CD 16 8D      [17] 1310 	call	_cpct_isKeyPressed
   097B D1            [10] 1311 	pop	de
   097C C1            [10] 1312 	pop	bc
   097D 7D            [ 4] 1313 	ld	a, l
   097E B7            [ 4] 1314 	or	a, a
   097F 28 18         [12] 1315 	jr	Z,00105$
   0981                    1316 00104$:
                           1317 ;src/game.c:338: *moved = g_move_player(DIR_NORTH, rotated);
   0981 C5            [11] 1318 	push	bc
   0982 D5            [11] 1319 	push	de
   0983 AF            [ 4] 1320 	xor	a, a
   0984 F5            [11] 1321 	push	af
   0985 33            [ 6] 1322 	inc	sp
   0986 CD DF 0D      [17] 1323 	call	_g_move_player
   0989 F1            [10] 1324 	pop	af
   098A 33            [ 6] 1325 	inc	sp
   098B 7D            [ 4] 1326 	ld	a, l
   098C C1            [10] 1327 	pop	bc
   098D 02            [ 7] 1328 	ld	(bc), a
                           1329 ;src/game.c:339: *eaten = g_eat_pod();
   098E CD C1 18      [17] 1330 	call	_g_eat_pod
   0991 4D            [ 4] 1331 	ld	c, l
   0992 E1            [10] 1332 	pop	hl
   0993 E5            [11] 1333 	push	hl
   0994 71            [ 7] 1334 	ld	(hl), c
                           1335 ;src/game.c:340: return true;
   0995 2E 01         [ 7] 1336 	ld	l, #0x01
   0997 18 37         [12] 1337 	jr	00116$
   0999                    1338 00105$:
                           1339 ;src/game.c:341: } else if (cpct_isKeyPressed(g_controls[KEY_DOWN]) ||
   0999 2A 56 A0      [16] 1340 	ld	hl, (#_g_controls + 2)
   099C C5            [11] 1341 	push	bc
   099D D5            [11] 1342 	push	de
   099E CD 16 8D      [17] 1343 	call	_cpct_isKeyPressed
   09A1 D1            [10] 1344 	pop	de
   09A2 C1            [10] 1345 	pop	bc
   09A3 7D            [ 4] 1346 	ld	a, l
   09A4 B7            [ 4] 1347 	or	a, a
   09A5 20 0E         [12] 1348 	jr	NZ,00101$
                           1349 ;src/game.c:342: cpct_isKeyPressed(g_controls[JOY_DOWN])) {
   09A7 2A 60 A0      [16] 1350 	ld	hl, (#_g_controls + 12)
   09AA C5            [11] 1351 	push	bc
   09AB D5            [11] 1352 	push	de
   09AC CD 16 8D      [17] 1353 	call	_cpct_isKeyPressed
   09AF D1            [10] 1354 	pop	de
   09B0 C1            [10] 1355 	pop	bc
   09B1 7D            [ 4] 1356 	ld	a, l
   09B2 B7            [ 4] 1357 	or	a, a
   09B3 28 19         [12] 1358 	jr	Z,00110$
   09B5                    1359 00101$:
                           1360 ;src/game.c:343: *moved = g_move_player(DIR_SOUTH, rotated);
   09B5 C5            [11] 1361 	push	bc
   09B6 D5            [11] 1362 	push	de
   09B7 3E 02         [ 7] 1363 	ld	a, #0x02
   09B9 F5            [11] 1364 	push	af
   09BA 33            [ 6] 1365 	inc	sp
   09BB CD DF 0D      [17] 1366 	call	_g_move_player
   09BE F1            [10] 1367 	pop	af
   09BF 33            [ 6] 1368 	inc	sp
   09C0 7D            [ 4] 1369 	ld	a, l
   09C1 C1            [10] 1370 	pop	bc
   09C2 02            [ 7] 1371 	ld	(bc), a
                           1372 ;src/game.c:344: *eaten = g_eat_pod();
   09C3 CD C1 18      [17] 1373 	call	_g_eat_pod
   09C6 4D            [ 4] 1374 	ld	c, l
   09C7 E1            [10] 1375 	pop	hl
   09C8 E5            [11] 1376 	push	hl
   09C9 71            [ 7] 1377 	ld	(hl), c
                           1378 ;src/game.c:345: return true;
   09CA 2E 01         [ 7] 1379 	ld	l, #0x01
   09CC 18 02         [12] 1380 	jr	00116$
   09CE                    1381 00110$:
                           1382 ;src/game.c:348: return false;
   09CE 2E 00         [ 7] 1383 	ld	l, #0x00
   09D0                    1384 00116$:
   09D0 DD F9         [10] 1385 	ld	sp, ix
   09D2 DD E1         [14] 1386 	pop	ix
   09D4 C9            [10] 1387 	ret
                           1388 ;src/game.c:352: static bool g_check_launch_bolts() {
                           1389 ;	---------------------------------
                           1390 ; Function g_check_launch_bolts
                           1391 ; ---------------------------------
   09D5                    1392 _g_check_launch_bolts:
                           1393 ;src/game.c:354: bool new_bolt = false;
                           1394 ;src/game.c:356: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   09D5 01 00 00      [10] 1395 	ld	bc,#0x0000
   09D8                    1396 00105$:
   09D8 3E 03         [ 7] 1397 	ld	a, #0x03
   09DA 90            [ 4] 1398 	sub	a, b
   09DB E2 E0 09      [10] 1399 	jp	PO, 00122$
   09DE EE 80         [ 7] 1400 	xor	a, #0x80
   09E0                    1401 00122$:
   09E0 FA 0F 0A      [10] 1402 	jp	M, 00103$
                           1403 ;src/game.c:357: if (g_check_collision(i)) {
   09E3 C5            [11] 1404 	push	bc
   09E4 C5            [11] 1405 	push	bc
   09E5 33            [ 6] 1406 	inc	sp
   09E6 CD 3B 0D      [17] 1407 	call	_g_check_collision
   09E9 33            [ 6] 1408 	inc	sp
   09EA 5D            [ 4] 1409 	ld	e, l
   09EB C1            [10] 1410 	pop	bc
   09EC CB 43         [ 8] 1411 	bit	0, e
   09EE 28 1C         [12] 1412 	jr	Z,00106$
                           1413 ;src/game.c:358: g_fire_bolt(i);
   09F0 C5            [11] 1414 	push	bc
   09F1 C5            [11] 1415 	push	bc
   09F2 33            [ 6] 1416 	inc	sp
   09F3 CD 37 17      [17] 1417 	call	_g_fire_bolt
   09F6 33            [ 6] 1418 	inc	sp
   09F7 C1            [10] 1419 	pop	bc
                           1420 ;src/game.c:359: g_enemies[i].fired = true;
   09F8 78            [ 4] 1421 	ld	a,b
   09F9 6F            [ 4] 1422 	ld	l,a
   09FA 17            [ 4] 1423 	rla
   09FB 9F            [ 4] 1424 	sbc	a, a
   09FC 67            [ 4] 1425 	ld	h, a
   09FD 29            [11] 1426 	add	hl, hl
   09FE 29            [11] 1427 	add	hl, hl
   09FF 29            [11] 1428 	add	hl, hl
   0A00 11 EB 9D      [10] 1429 	ld	de, #_g_enemies
   0A03 19            [11] 1430 	add	hl, de
   0A04 11 07 00      [10] 1431 	ld	de, #0x0007
   0A07 19            [11] 1432 	add	hl, de
   0A08 36 01         [10] 1433 	ld	(hl), #0x01
                           1434 ;src/game.c:360: new_bolt = true;
   0A0A 0E 01         [ 7] 1435 	ld	c, #0x01
   0A0C                    1436 00106$:
                           1437 ;src/game.c:356: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   0A0C 04            [ 4] 1438 	inc	b
   0A0D 18 C9         [12] 1439 	jr	00105$
   0A0F                    1440 00103$:
                           1441 ;src/game.c:364: return new_bolt;
   0A0F 69            [ 4] 1442 	ld	l, c
   0A10 C9            [10] 1443 	ret
                           1444 ;src/game.c:368: static bool g_play_level(void) {
                           1445 ;	---------------------------------
                           1446 ; Function g_play_level
                           1447 ; ---------------------------------
   0A11                    1448 _g_play_level:
   0A11 DD E5         [15] 1449 	push	ix
   0A13 DD 21 00 00   [14] 1450 	ld	ix,#0
   0A17 DD 39         [15] 1451 	add	ix,sp
   0A19 21 F1 FF      [10] 1452 	ld	hl, #-15
   0A1C 39            [11] 1453 	add	hl, sp
   0A1D F9            [ 6] 1454 	ld	sp, hl
                           1455 ;src/game.c:370: bool e_mv = false, e_sh = false, s_up = false, b_mv = false;
   0A1E DD 36 FF 00   [19] 1456 	ld	-1 (ix), #0x00
   0A22 DD 36 F1 00   [19] 1457 	ld	-15 (ix), #0x00
   0A26 DD 36 F9 00   [19] 1458 	ld	-7 (ix), #0x00
                           1459 ;src/game.c:371: bool p_rt = false, p_mv = false, p_et = false, input = false;
   0A2A DD 36 FB 00   [19] 1460 	ld	-5 (ix), #0x00
   0A2E DD 36 FA 00   [19] 1461 	ld	-6 (ix), #0x00
   0A32 DD 36 F7 00   [19] 1462 	ld	-9 (ix), #0x00
                           1463 ;src/game.c:372: bool pause = false, success = false, quit = false, victory = false;
   0A36 DD 36 F4 00   [19] 1464 	ld	-12 (ix), #0x00
   0A3A DD 36 F3 00   [19] 1465 	ld	-13 (ix), #0x00
   0A3E DD 36 F2 00   [19] 1466 	ld	-14 (ix), #0x00
   0A42 DD 36 F6 00   [19] 1467 	ld	-10 (ix), #0x00
                           1468 ;src/game.c:377: g_reset_player();
   0A46 CD F9 07      [17] 1469 	call	_g_reset_player
                           1470 ;src/game.c:378: g_reset_enemies();
   0A49 CD 9B 0E      [17] 1471 	call	_g_reset_enemies
                           1472 ;src/game.c:379: g_draw_HUD();
   0A4C CD 20 05      [17] 1473 	call	_g_draw_HUD
                           1474 ;src/game.c:380: v_draw_grid();
   0A4F CD 35 41      [17] 1475 	call	_v_draw_grid
                           1476 ;src/game.c:381: v_draw_enemies();
   0A52 CD 14 38      [17] 1477 	call	_v_draw_enemies
                           1478 ;src/game.c:383: max_b_tm = g_pods_left;
   0A55 3A EC 9F      [13] 1479 	ld	a,(#_g_pods_left + 0)
   0A58 DD 77 F5      [19] 1480 	ld	-11 (ix), a
                           1481 ;src/game.c:384: sc_mod = g_current_level % 2 == 0 ? 50 : g_current_level;
   0A5B 21 ED 9F      [10] 1482 	ld	hl,#_g_current_level+0
   0A5E CB 46         [12] 1483 	bit	0, (hl)
   0A60 20 04         [12] 1484 	jr	NZ,00153$
   0A62 0E 32         [ 7] 1485 	ld	c, #0x32
   0A64 18 04         [12] 1486 	jr	00154$
   0A66                    1487 00153$:
   0A66 21 ED 9F      [10] 1488 	ld	hl,#_g_current_level + 0
   0A69 4E            [ 7] 1489 	ld	c, (hl)
   0A6A                    1490 00154$:
   0A6A DD 71 F8      [19] 1491 	ld	-8 (ix), c
                           1492 ;src/game.c:387: v_draw_launch();
   0A6D CD BE 35      [17] 1493 	call	_v_draw_launch
                           1494 ;src/game.c:388: PlaySFX(4, CHANNEL_A, MAX_VOL);
   0A70 21 00 00      [10] 1495 	ld	hl, #0x0000
   0A73 E5            [11] 1496 	push	hl
   0A74 3E 04         [ 7] 1497 	ld	a, #0x04
   0A76 F5            [11] 1498 	push	af
   0A77 33            [ 6] 1499 	inc	sp
   0A78 CD EF 68      [17] 1500 	call	_PlaySFX
                           1501 ;src/game.c:389: u_wait(20000);
   0A7B 33            [ 6] 1502 	inc	sp
   0A7C 21 20 4E      [10] 1503 	ld	hl,#0x4e20
   0A7F E3            [19] 1504 	ex	(sp),hl
   0A80 CD E4 2A      [17] 1505 	call	_u_wait
   0A83 F1            [10] 1506 	pop	af
                           1507 ;src/game.c:390: v_draw_grid();
   0A84 CD 35 41      [17] 1508 	call	_v_draw_grid
                           1509 ;src/game.c:391: v_draw_player();
   0A87 CD E5 35      [17] 1510 	call	_v_draw_player
                           1511 ;src/game.c:393: while (!quit && !success) {
   0A8A                    1512 00144$:
   0A8A DD CB F2 46   [20] 1513 	bit	0, -14 (ix)
   0A8E C2 A4 0C      [10] 1514 	jp	NZ, 00146$
   0A91 DD CB F3 46   [20] 1515 	bit	0, -13 (ix)
   0A95 C2 A4 0C      [10] 1516 	jp	NZ, 00146$
                           1517 ;src/game.c:396: if (g_frame_c % FC_TICK == 0) {
   0A98 3E 05         [ 7] 1518 	ld	a, #0x05
   0A9A F5            [11] 1519 	push	af
   0A9B 33            [ 6] 1520 	inc	sp
   0A9C 3A 8D A2      [13] 1521 	ld	a, (_g_frame_c)
   0A9F F5            [11] 1522 	push	af
   0AA0 33            [ 6] 1523 	inc	sp
   0AA1 CD 3C 8E      [17] 1524 	call	__moduchar
   0AA4 F1            [10] 1525 	pop	af
   0AA5 7D            [ 4] 1526 	ld	a, l
   0AA6 B7            [ 4] 1527 	or	a, a
   0AA7 C2 A3 0B      [10] 1528 	jp	NZ, 00121$
                           1529 ;src/game.c:399: input = g_check_input_movement(&p_mv, &p_rt, &p_et);
   0AAA 21 06 00      [10] 1530 	ld	hl, #0x0006
   0AAD 39            [11] 1531 	add	hl, sp
   0AAE EB            [ 4] 1532 	ex	de,hl
   0AAF 21 0A 00      [10] 1533 	ld	hl, #0x000a
   0AB2 39            [11] 1534 	add	hl, sp
   0AB3 4D            [ 4] 1535 	ld	c, l
   0AB4 44            [ 4] 1536 	ld	b, h
   0AB5 21 09 00      [10] 1537 	ld	hl, #0x0009
   0AB8 39            [11] 1538 	add	hl, sp
   0AB9 D5            [11] 1539 	push	de
   0ABA C5            [11] 1540 	push	bc
   0ABB E5            [11] 1541 	push	hl
   0ABC CD D1 08      [17] 1542 	call	_g_check_input_movement
   0ABF F1            [10] 1543 	pop	af
   0AC0 F1            [10] 1544 	pop	af
   0AC1 F1            [10] 1545 	pop	af
   0AC2 4D            [ 4] 1546 	ld	c, l
                           1547 ;src/game.c:400: if (!input)
   0AC3 CB 45         [ 8] 1548 	bit	0, l
   0AC5 20 2B         [12] 1549 	jr	NZ,00102$
                           1550 ;src/game.c:401: input = g_check_input_meta(&pause, &quit, &success, &victory);
   0AC7 21 05 00      [10] 1551 	ld	hl, #0x0005
   0ACA 39            [11] 1552 	add	hl, sp
   0ACB EB            [ 4] 1553 	ex	de,hl
   0ACC 21 02 00      [10] 1554 	ld	hl, #0x0002
   0ACF 39            [11] 1555 	add	hl, sp
   0AD0 DD 75 FD      [19] 1556 	ld	-3 (ix), l
   0AD3 DD 74 FE      [19] 1557 	ld	-2 (ix), h
   0AD6 21 01 00      [10] 1558 	ld	hl, #0x0001
   0AD9 39            [11] 1559 	add	hl, sp
   0ADA 4D            [ 4] 1560 	ld	c, l
   0ADB 44            [ 4] 1561 	ld	b, h
   0ADC 21 03 00      [10] 1562 	ld	hl, #0x0003
   0ADF 39            [11] 1563 	add	hl, sp
   0AE0 D5            [11] 1564 	push	de
   0AE1 DD 5E FD      [19] 1565 	ld	e,-3 (ix)
   0AE4 DD 56 FE      [19] 1566 	ld	d,-2 (ix)
   0AE7 D5            [11] 1567 	push	de
   0AE8 C5            [11] 1568 	push	bc
   0AE9 E5            [11] 1569 	push	hl
   0AEA CD 3C 08      [17] 1570 	call	_g_check_input_meta
   0AED F1            [10] 1571 	pop	af
   0AEE F1            [10] 1572 	pop	af
   0AEF F1            [10] 1573 	pop	af
   0AF0 F1            [10] 1574 	pop	af
   0AF1 4D            [ 4] 1575 	ld	c, l
   0AF2                    1576 00102$:
                           1577 ;src/game.c:404: if (input)
   0AF2 CB 41         [ 8] 1578 	bit	0, c
   0AF4 28 03         [12] 1579 	jr	Z,00104$
                           1580 ;src/game.c:405: u_clear_input();
   0AF6 CD 1D 2F      [17] 1581 	call	_u_clear_input
   0AF9                    1582 00104$:
                           1583 ;src/game.c:408: if (pause) {
   0AF9 DD CB F4 46   [20] 1584 	bit	0, -12 (ix)
   0AFD 28 10         [12] 1585 	jr	Z,00114$
                           1586 ;src/game.c:411: g_pause();
   0AFF CD D0 0D      [17] 1587 	call	_g_pause
                           1588 ;src/game.c:414: v_draw_grid();
   0B02 CD 35 41      [17] 1589 	call	_v_draw_grid
                           1590 ;src/game.c:415: v_draw_player();
   0B05 CD E5 35      [17] 1591 	call	_v_draw_player
                           1592 ;src/game.c:416: pause = false;
   0B08 DD 36 F4 00   [19] 1593 	ld	-12 (ix), #0x00
                           1594 ;src/game.c:417: continue;
   0B0C C3 8A 0A      [10] 1595 	jp	00144$
   0B0F                    1596 00114$:
                           1597 ;src/game.c:418: } else if (quit) {
   0B0F DD CB F2 46   [20] 1598 	bit	0, -14 (ix)
   0B13 28 2A         [12] 1599 	jr	Z,00111$
                           1600 ;src/game.c:421: g_current_score = 0;
   0B15 AF            [ 4] 1601 	xor	a, a
   0B16 FD 21 66 A0   [14] 1602 	ld	iy, #_g_current_score
   0B1A FD 77 00      [19] 1603 	ld	0 (iy), a
   0B1D FD 77 01      [19] 1604 	ld	1 (iy), a
   0B20 FD 77 02      [19] 1605 	ld	2 (iy), a
   0B23 FD 77 03      [19] 1606 	ld	3 (iy), a
                           1607 ;src/game.c:422: b_score = 0;
   0B26 AF            [ 4] 1608 	xor	a, a
   0B27 FD 21 6A A0   [14] 1609 	ld	iy, #_b_score
   0B2B FD 77 00      [19] 1610 	ld	0 (iy), a
   0B2E FD 77 01      [19] 1611 	ld	1 (iy), a
   0B31 FD 77 02      [19] 1612 	ld	2 (iy), a
   0B34 FD 77 03      [19] 1613 	ld	3 (iy), a
                           1614 ;src/game.c:423: g_lives_left = 0;
   0B37 21 EF 9F      [10] 1615 	ld	hl,#_g_lives_left + 0
   0B3A 36 00         [10] 1616 	ld	(hl), #0x00
                           1617 ;src/game.c:424: continue;
   0B3C C3 8A 0A      [10] 1618 	jp	00144$
   0B3F                    1619 00111$:
                           1620 ;src/game.c:425: } else if (success) {
   0B3F DD CB F3 46   [20] 1621 	bit	0, -13 (ix)
   0B43 C2 8A 0A      [10] 1622 	jp	NZ, 00144$
                           1623 ;src/game.c:429: } else if (victory) {
   0B46 DD CB F6 46   [20] 1624 	bit	0, -10 (ix)
   0B4A 28 0D         [12] 1625 	jr	Z,00112$
                           1626 ;src/game.c:432: g_current_level = 8;
   0B4C 21 ED 9F      [10] 1627 	ld	hl,#_g_current_level + 0
   0B4F 36 08         [10] 1628 	ld	(hl), #0x08
                           1629 ;src/game.c:433: g_current_round = 1;
   0B51 21 EE 9F      [10] 1630 	ld	hl,#_g_current_round + 0
   0B54 36 01         [10] 1631 	ld	(hl), #0x01
                           1632 ;src/game.c:434: continue;
   0B56 C3 8A 0A      [10] 1633 	jp	00144$
   0B59                    1634 00112$:
                           1635 ;src/game.c:438: if (p_et) {
   0B59 DD CB F7 46   [20] 1636 	bit	0, -9 (ix)
   0B5D 28 37         [12] 1637 	jr	Z,00117$
                           1638 ;src/game.c:439: g_pods_left--;
   0B5F 21 EC 9F      [10] 1639 	ld	hl, #_g_pods_left+0
   0B62 35            [11] 1640 	dec	(hl)
                           1641 ;src/game.c:440: g_current_score += (sc_mod * g_current_round);
   0B63 21 EE 9F      [10] 1642 	ld	hl,#_g_current_round + 0
   0B66 5E            [ 7] 1643 	ld	e, (hl)
   0B67 DD 66 F8      [19] 1644 	ld	h, -8 (ix)
   0B6A 2E 00         [ 7] 1645 	ld	l, #0x00
   0B6C 55            [ 4] 1646 	ld	d, l
   0B6D 06 08         [ 7] 1647 	ld	b, #0x08
   0B6F                    1648 00263$:
   0B6F 29            [11] 1649 	add	hl, hl
   0B70 30 01         [12] 1650 	jr	NC,00264$
   0B72 19            [11] 1651 	add	hl, de
   0B73                    1652 00264$:
   0B73 10 FA         [13] 1653 	djnz	00263$
   0B75 4D            [ 4] 1654 	ld	c, l
   0B76 44            [ 4] 1655 	ld	b, h
   0B77 78            [ 4] 1656 	ld	a, b
   0B78 17            [ 4] 1657 	rla
   0B79 9F            [ 4] 1658 	sbc	a, a
   0B7A 5F            [ 4] 1659 	ld	e, a
   0B7B 57            [ 4] 1660 	ld	d, a
   0B7C 21 66 A0      [10] 1661 	ld	hl, #_g_current_score
   0B7F 7E            [ 7] 1662 	ld	a, (hl)
   0B80 81            [ 4] 1663 	add	a, c
   0B81 77            [ 7] 1664 	ld	(hl), a
   0B82 23            [ 6] 1665 	inc	hl
   0B83 7E            [ 7] 1666 	ld	a, (hl)
   0B84 88            [ 4] 1667 	adc	a, b
   0B85 77            [ 7] 1668 	ld	(hl), a
   0B86 23            [ 6] 1669 	inc	hl
   0B87 7E            [ 7] 1670 	ld	a, (hl)
   0B88 8B            [ 4] 1671 	adc	a, e
   0B89 77            [ 7] 1672 	ld	(hl), a
   0B8A 23            [ 6] 1673 	inc	hl
   0B8B 7E            [ 7] 1674 	ld	a, (hl)
   0B8C 8A            [ 4] 1675 	adc	a, d
   0B8D 77            [ 7] 1676 	ld	(hl), a
                           1677 ;src/game.c:441: p_et = false;
   0B8E DD 36 F7 00   [19] 1678 	ld	-9 (ix), #0x00
                           1679 ;src/game.c:442: s_up = true;
   0B92 DD 36 F9 01   [19] 1680 	ld	-7 (ix), #0x01
   0B96                    1681 00117$:
                           1682 ;src/game.c:446: if (s_up) {
   0B96 DD CB F9 46   [20] 1683 	bit	0, -7 (ix)
   0B9A 28 07         [12] 1684 	jr	Z,00121$
                           1685 ;src/game.c:449: g_draw_score();
   0B9C CD 6C 07      [17] 1686 	call	_g_draw_score
                           1687 ;src/game.c:450: s_up = false;
   0B9F DD 36 F9 00   [19] 1688 	ld	-7 (ix), #0x00
   0BA3                    1689 00121$:
                           1690 ;src/game.c:454: if (g_frame_c % FC_TICK == 3) {
   0BA3 3E 05         [ 7] 1691 	ld	a, #0x05
   0BA5 F5            [11] 1692 	push	af
   0BA6 33            [ 6] 1693 	inc	sp
   0BA7 3A 8D A2      [13] 1694 	ld	a, (_g_frame_c)
   0BAA F5            [11] 1695 	push	af
   0BAB 33            [ 6] 1696 	inc	sp
   0BAC CD 3C 8E      [17] 1697 	call	__moduchar
   0BAF F1            [10] 1698 	pop	af
   0BB0 7D            [ 4] 1699 	ld	a, l
   0BB1 D6 03         [ 7] 1700 	sub	a, #0x03
   0BB3 20 18         [12] 1701 	jr	NZ,00125$
                           1702 ;src/game.c:457: b_mv = g_move_bolts();
   0BB5 CD 95 13      [17] 1703 	call	_g_move_bolts
                           1704 ;src/game.c:458: e_sh = g_check_launch_bolts();
   0BB8 CD D5 09      [17] 1705 	call	_g_check_launch_bolts
   0BBB DD 75 F1      [19] 1706 	ld	-15 (ix), l
                           1707 ;src/game.c:462: if (g_check_death()) {
   0BBE CD E8 0C      [17] 1708 	call	_g_check_death
   0BC1 CB 45         [ 8] 1709 	bit	0, l
   0BC3 28 08         [12] 1710 	jr	Z,00125$
                           1711 ;src/game.c:465: g_explode_player();
   0BC5 CD D3 1B      [17] 1712 	call	_g_explode_player
                           1713 ;src/game.c:466: return false;
   0BC8 2E 00         [ 7] 1714 	ld	l, #0x00
   0BCA C3 E3 0C      [10] 1715 	jp	00151$
   0BCD                    1716 00125$:
                           1717 ;src/game.c:471: if (g_frame_c % FC_TICK == 3)
   0BCD 3E 05         [ 7] 1718 	ld	a, #0x05
   0BCF F5            [11] 1719 	push	af
   0BD0 33            [ 6] 1720 	inc	sp
   0BD1 3A 8D A2      [13] 1721 	ld	a, (_g_frame_c)
   0BD4 F5            [11] 1722 	push	af
   0BD5 33            [ 6] 1723 	inc	sp
   0BD6 CD 3C 8E      [17] 1724 	call	__moduchar
   0BD9 F1            [10] 1725 	pop	af
   0BDA 7D            [ 4] 1726 	ld	a, l
   0BDB D6 03         [ 7] 1727 	sub	a, #0x03
   0BDD 20 06         [12] 1728 	jr	NZ,00127$
                           1729 ;src/game.c:472: e_mv = g_move_enemies();
   0BDF CD 1E 11      [17] 1730 	call	_g_move_enemies
   0BE2 DD 75 FF      [19] 1731 	ld	-1 (ix), l
   0BE5                    1732 00127$:
                           1733 ;src/game.c:475: if (g_bolts_need_redraw() || e_sh || p_mv) {
   0BE5 CD 3C 1C      [17] 1734 	call	_g_bolts_need_redraw
   0BE8 CB 45         [ 8] 1735 	bit	0, l
   0BEA 20 0C         [12] 1736 	jr	NZ,00133$
   0BEC DD CB F1 46   [20] 1737 	bit	0, -15 (ix)
   0BF0 20 06         [12] 1738 	jr	NZ,00133$
   0BF2 DD CB FA 46   [20] 1739 	bit	0, -6 (ix)
   0BF6 28 3E         [12] 1740 	jr	Z,00134$
   0BF8                    1741 00133$:
                           1742 ;src/game.c:477: if (g_bolts_need_redraw() || e_sh) {
   0BF8 CD 3C 1C      [17] 1743 	call	_g_bolts_need_redraw
   0BFB CB 45         [ 8] 1744 	bit	0, l
   0BFD 20 06         [12] 1745 	jr	NZ,00128$
   0BFF DD CB F1 46   [20] 1746 	bit	0, -15 (ix)
   0C03 28 08         [12] 1747 	jr	Z,00129$
   0C05                    1748 00128$:
                           1749 ;src/game.c:478: v_draw_bolts(true);
   0C05 3E 01         [ 7] 1750 	ld	a, #0x01
   0C07 F5            [11] 1751 	push	af
   0C08 33            [ 6] 1752 	inc	sp
   0C09 CD A8 3A      [17] 1753 	call	_v_draw_bolts
   0C0C 33            [ 6] 1754 	inc	sp
   0C0D                    1755 00129$:
                           1756 ;src/game.c:481: if (p_mv) {
   0C0D DD CB FA 46   [20] 1757 	bit	0, -6 (ix)
   0C11 28 18         [12] 1758 	jr	Z,00132$
                           1759 ;src/game.c:482: g_player.boost = !p_rt;
   0C13 DD 7E FB      [19] 1760 	ld	a, -5 (ix)
   0C16 EE 01         [ 7] 1761 	xor	a, #0x01
   0C18 4F            [ 4] 1762 	ld	c, a
   0C19 21 F7 9F      [10] 1763 	ld	hl, #(_g_player + 0x0007)
   0C1C 71            [ 7] 1764 	ld	(hl), c
                           1765 ;src/game.c:483: v_draw_player_bb(r_px, r_py);
   0C1D 3A 6F A0      [13] 1766 	ld	a, (_r_py)
   0C20 F5            [11] 1767 	push	af
   0C21 33            [ 6] 1768 	inc	sp
   0C22 3A 6E A0      [13] 1769 	ld	a, (_r_px)
   0C25 F5            [11] 1770 	push	af
   0C26 33            [ 6] 1771 	inc	sp
   0C27 CD 46 3E      [17] 1772 	call	_v_draw_player_bb
   0C2A F1            [10] 1773 	pop	af
   0C2B                    1774 00132$:
                           1775 ;src/game.c:486: v_draw_player();
   0C2B CD E5 35      [17] 1776 	call	_v_draw_player
                           1777 ;src/game.c:488: p_mv = false;
   0C2E DD 36 FA 00   [19] 1778 	ld	-6 (ix), #0x00
                           1779 ;src/game.c:489: p_rt = false;
   0C32 DD 36 FB 00   [19] 1780 	ld	-5 (ix), #0x00
   0C36                    1781 00134$:
                           1782 ;src/game.c:492: if (e_mv) {
   0C36 DD CB FF 46   [20] 1783 	bit	0, -1 (ix)
   0C3A 28 07         [12] 1784 	jr	Z,00138$
                           1785 ;src/game.c:495: v_draw_enemies();
   0C3C CD 14 38      [17] 1786 	call	_v_draw_enemies
                           1787 ;src/game.c:497: e_mv = false;
   0C3F DD 36 FF 00   [19] 1788 	ld	-1 (ix), #0x00
   0C43                    1789 00138$:
                           1790 ;src/game.c:501: if (g_pods_left == 0) {
   0C43 3A EC 9F      [13] 1791 	ld	a,(#_g_pods_left + 0)
   0C46 B7            [ 4] 1792 	or	a, a
   0C47 20 4E         [12] 1793 	jr	NZ,00140$
                           1794 ;src/game.c:504: b_tm = max_b_tm - g_clock.s;
   0C49 DD 4E F5      [19] 1795 	ld	c, -11 (ix)
   0C4C 06 00         [ 7] 1796 	ld	b, #0x00
   0C4E 2A 95 A2      [16] 1797 	ld	hl, (#(_g_clock + 0x0002) + 0)
   0C51 79            [ 4] 1798 	ld	a, c
   0C52 95            [ 4] 1799 	sub	a, l
   0C53 4F            [ 4] 1800 	ld	c, a
   0C54 78            [ 4] 1801 	ld	a, b
   0C55 9C            [ 4] 1802 	sbc	a, h
   0C56 47            [ 4] 1803 	ld	b, a
   0C57 59            [ 4] 1804 	ld	e, c
                           1805 ;src/game.c:505: b_score = b_tm > 0 ? b_tm * g_current_level * g_current_round : 0;
   0C58 78            [ 4] 1806 	ld	a,b
   0C59 57            [ 4] 1807 	ld	d,a
   0C5A B1            [ 4] 1808 	or	a,c
   0C5B 28 1E         [12] 1809 	jr	Z,00155$
   0C5D 21 ED 9F      [10] 1810 	ld	hl,#_g_current_level + 0
   0C60 4E            [ 7] 1811 	ld	c, (hl)
   0C61 06 00         [ 7] 1812 	ld	b, #0x00
   0C63 C5            [11] 1813 	push	bc
   0C64 D5            [11] 1814 	push	de
   0C65 CD 5D 8E      [17] 1815 	call	__mulint
   0C68 F1            [10] 1816 	pop	af
   0C69 F1            [10] 1817 	pop	af
   0C6A 4D            [ 4] 1818 	ld	c, l
   0C6B 44            [ 4] 1819 	ld	b, h
   0C6C 21 EE 9F      [10] 1820 	ld	hl,#_g_current_round + 0
   0C6F 5E            [ 7] 1821 	ld	e, (hl)
   0C70 16 00         [ 7] 1822 	ld	d, #0x00
   0C72 D5            [11] 1823 	push	de
   0C73 C5            [11] 1824 	push	bc
   0C74 CD 5D 8E      [17] 1825 	call	__mulint
   0C77 F1            [10] 1826 	pop	af
   0C78 F1            [10] 1827 	pop	af
   0C79 18 03         [12] 1828 	jr	00156$
   0C7B                    1829 00155$:
   0C7B 21 00 00      [10] 1830 	ld	hl, #0x0000
   0C7E                    1831 00156$:
   0C7E FD 21 6A A0   [14] 1832 	ld	iy, #_b_score
   0C82 FD 75 00      [19] 1833 	ld	0 (iy), l
   0C85 FD 74 01      [19] 1834 	ld	1 (iy), h
   0C88 FD 36 02 00   [19] 1835 	ld	2 (iy), #0x00
   0C8C FD 36 03 00   [19] 1836 	ld	3 (iy), #0x00
                           1837 ;src/game.c:507: success = true;
   0C90 DD 36 F3 01   [19] 1838 	ld	-13 (ix), #0x01
                           1839 ;src/game.c:508: continue;
   0C94 C3 8A 0A      [10] 1840 	jp	00144$
   0C97                    1841 00140$:
                           1842 ;src/game.c:511: if (g_bolt_count)
   0C97 3A 8E A2      [13] 1843 	ld	a,(#_g_bolt_count + 0)
   0C9A B7            [ 4] 1844 	or	a, a
   0C9B CA 8A 0A      [10] 1845 	jp	Z, 00144$
                           1846 ;src/game.c:512: v_scrub_grid_edges_slice();
   0C9E CD 64 41      [17] 1847 	call	_v_scrub_grid_edges_slice
   0CA1 C3 8A 0A      [10] 1848 	jp	00144$
   0CA4                    1849 00146$:
                           1850 ;src/game.c:515: if (quit)
   0CA4 DD CB F2 46   [20] 1851 	bit	0, -14 (ix)
   0CA8 28 04         [12] 1852 	jr	Z,00148$
                           1853 ;src/game.c:516: return false;
   0CAA 2E 00         [ 7] 1854 	ld	l, #0x00
   0CAC 18 35         [12] 1855 	jr	00151$
   0CAE                    1856 00148$:
                           1857 ;src/game.c:518: if (success) {
   0CAE DD CB F3 46   [20] 1858 	bit	0, -13 (ix)
   0CB2 28 2C         [12] 1859 	jr	Z,00150$
                           1860 ;src/game.c:521: u_clear_input();
   0CB4 CD 1D 2F      [17] 1861 	call	_u_clear_input
                           1862 ;src/game.c:522: g_draw_stage_clear();
   0CB7 CD 9C 19      [17] 1863 	call	_g_draw_stage_clear
                           1864 ;src/game.c:523: cpct_setBorder(HW_LIME);
   0CBA 21 10 1A      [10] 1865 	ld	hl, #0x1a10
   0CBD E5            [11] 1866 	push	hl
   0CBE CD 43 8D      [17] 1867 	call	_cpct_setPALColour
                           1868 ;src/game.c:524: PlaySFX(3, CHANNEL_A, MAX_VOL);
   0CC1 21 00 00      [10] 1869 	ld	hl, #0x0000
   0CC4 E5            [11] 1870 	push	hl
   0CC5 3E 03         [ 7] 1871 	ld	a, #0x03
   0CC7 F5            [11] 1872 	push	af
   0CC8 33            [ 6] 1873 	inc	sp
   0CC9 CD EF 68      [17] 1874 	call	_PlaySFX
   0CCC F1            [10] 1875 	pop	af
   0CCD 33            [ 6] 1876 	inc	sp
                           1877 ;src/game.c:525: u_clear_input();
   0CCE CD 1D 2F      [17] 1878 	call	_u_clear_input
                           1879 ;src/game.c:526: g_stage_clear();
   0CD1 CD 94 0D      [17] 1880 	call	_g_stage_clear
                           1881 ;src/game.c:527: cpct_setBorder(HW_BLACK);
   0CD4 21 10 14      [10] 1882 	ld	hl, #0x1410
   0CD7 E5            [11] 1883 	push	hl
   0CD8 CD 43 8D      [17] 1884 	call	_cpct_setPALColour
                           1885 ;src/game.c:528: return success;
   0CDB DD 6E F3      [19] 1886 	ld	l, -13 (ix)
   0CDE 18 03         [12] 1887 	jr	00151$
   0CE0                    1888 00150$:
                           1889 ;src/game.c:531: return success;
   0CE0 DD 6E F3      [19] 1890 	ld	l, -13 (ix)
   0CE3                    1891 00151$:
   0CE3 DD F9         [10] 1892 	ld	sp, ix
   0CE5 DD E1         [14] 1893 	pop	ix
   0CE7 C9            [10] 1894 	ret
                           1895 ;src/game.c:534: static bool g_check_death(void) {
                           1896 ;	---------------------------------
                           1897 ; Function g_check_death
                           1898 ; ---------------------------------
   0CE8                    1899 _g_check_death:
                           1900 ;src/game.c:536: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   0CE8 0E 00         [ 7] 1901 	ld	c, #0x00
   0CEA                    1902 00107$:
   0CEA 3E 03         [ 7] 1903 	ld	a, #0x03
   0CEC 91            [ 4] 1904 	sub	a, c
   0CED E2 F2 0C      [10] 1905 	jp	PO, 00127$
   0CF0 EE 80         [ 7] 1906 	xor	a, #0x80
   0CF2                    1907 00127$:
   0CF2 FA 38 0D      [10] 1908 	jp	M, 00105$
                           1909 ;src/game.c:538: if (g_bolts[i].active) {
   0CF5 79            [ 4] 1910 	ld	a, c
   0CF6 CB 07         [ 8] 1911 	rlc	a
   0CF8 9F            [ 4] 1912 	sbc	a, a
   0CF9 47            [ 4] 1913 	ld	b, a
   0CFA 69            [ 4] 1914 	ld	l, c
   0CFB 60            [ 4] 1915 	ld	h, b
   0CFC 29            [11] 1916 	add	hl, hl
   0CFD 09            [11] 1917 	add	hl, bc
   0CFE 29            [11] 1918 	add	hl, hl
   0CFF 09            [11] 1919 	add	hl, bc
   0D00 29            [11] 1920 	add	hl, hl
   0D01 EB            [ 4] 1921 	ex	de,hl
   0D02 7B            [ 4] 1922 	ld	a, e
   0D03 C6 0B         [ 7] 1923 	add	a, #<(_g_bolts)
   0D05 5F            [ 4] 1924 	ld	e, a
   0D06 7A            [ 4] 1925 	ld	a, d
   0D07 CE 9E         [ 7] 1926 	adc	a, #>(_g_bolts)
   0D09 57            [ 4] 1927 	ld	d, a
   0D0A D5            [11] 1928 	push	de
   0D0B FD E1         [14] 1929 	pop	iy
   0D0D FD 46 05      [19] 1930 	ld	b, 5 (iy)
   0D10 CB 40         [ 8] 1931 	bit	0, b
   0D12 28 21         [12] 1932 	jr	Z,00108$
                           1933 ;src/game.c:540: if (u_check_collide(g_player.x, g_player.y, g_bolts[i].x, g_bolts[i].y))
   0D14 6B            [ 4] 1934 	ld	l, e
   0D15 62            [ 4] 1935 	ld	h, d
   0D16 23            [ 6] 1936 	inc	hl
   0D17 23            [ 6] 1937 	inc	hl
   0D18 46            [ 7] 1938 	ld	b, (hl)
   0D19 EB            [ 4] 1939 	ex	de,hl
   0D1A 23            [ 6] 1940 	inc	hl
   0D1B 56            [ 7] 1941 	ld	d, (hl)
   0D1C 3A F1 9F      [13] 1942 	ld	a, (#_g_player + 1)
   0D1F 21 F0 9F      [10] 1943 	ld	hl, #_g_player + 0
   0D22 5E            [ 7] 1944 	ld	e, (hl)
   0D23 C5            [11] 1945 	push	bc
   0D24 4A            [ 4] 1946 	ld	c, d
   0D25 C5            [11] 1947 	push	bc
   0D26 57            [ 4] 1948 	ld	d,a
   0D27 D5            [11] 1949 	push	de
   0D28 CD 83 2F      [17] 1950 	call	_u_check_collide
   0D2B F1            [10] 1951 	pop	af
   0D2C F1            [10] 1952 	pop	af
   0D2D C1            [10] 1953 	pop	bc
   0D2E CB 45         [ 8] 1954 	bit	0, l
   0D30 28 03         [12] 1955 	jr	Z,00108$
                           1956 ;src/game.c:541: return true;
   0D32 2E 01         [ 7] 1957 	ld	l, #0x01
   0D34 C9            [10] 1958 	ret
   0D35                    1959 00108$:
                           1960 ;src/game.c:536: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   0D35 0C            [ 4] 1961 	inc	c
   0D36 18 B2         [12] 1962 	jr	00107$
   0D38                    1963 00105$:
                           1964 ;src/game.c:545: return false;
   0D38 2E 00         [ 7] 1965 	ld	l, #0x00
   0D3A C9            [10] 1966 	ret
                           1967 ;src/game.c:549: static bool g_check_collision(const dir_t enemy) {
                           1968 ;	---------------------------------
                           1969 ; Function g_check_collision
                           1970 ; ---------------------------------
   0D3B                    1971 _g_check_collision:
   0D3B DD E5         [15] 1972 	push	ix
   0D3D DD 21 00 00   [14] 1973 	ld	ix,#0
   0D41 DD 39         [15] 1974 	add	ix,sp
                           1975 ;src/game.c:555: if (g_enemies[enemy].loc == (g_player.x))
   0D43 DD 6E 04      [19] 1976 	ld	l, 4 (ix)
   0D46 DD 7E 04      [19] 1977 	ld	a, 4 (ix)
   0D49 17            [ 4] 1978 	rla
   0D4A 9F            [ 4] 1979 	sbc	a, a
   0D4B 67            [ 4] 1980 	ld	h, a
   0D4C 29            [11] 1981 	add	hl, hl
   0D4D 29            [11] 1982 	add	hl, hl
   0D4E 29            [11] 1983 	add	hl, hl
   0D4F 4D            [ 4] 1984 	ld	c, l
   0D50 44            [ 4] 1985 	ld	b, h
                           1986 ;src/game.c:552: switch (enemy) {
   0D51 DD 7E 04      [19] 1987 	ld	a, 4 (ix)
   0D54 B7            [ 4] 1988 	or	a, a
   0D55 28 16         [12] 1989 	jr	Z,00102$
   0D57 DD 7E 04      [19] 1990 	ld	a, 4 (ix)
   0D5A 3D            [ 4] 1991 	dec	a
   0D5B 28 1F         [12] 1992 	jr	Z,00106$
   0D5D DD 7E 04      [19] 1993 	ld	a, 4 (ix)
   0D60 D6 02         [ 7] 1994 	sub	a, #0x02
   0D62 28 09         [12] 1995 	jr	Z,00102$
   0D64 DD 7E 04      [19] 1996 	ld	a, 4 (ix)
   0D67 D6 03         [ 7] 1997 	sub	a, #0x03
   0D69 28 11         [12] 1998 	jr	Z,00106$
   0D6B 18 1E         [12] 1999 	jr	00109$
                           2000 ;src/game.c:554: case DIR_SOUTH:
   0D6D                    2001 00102$:
                           2002 ;src/game.c:555: if (g_enemies[enemy].loc == (g_player.x))
   0D6D 21 EC 9D      [10] 2003 	ld	hl,#_g_enemies+0+1
   0D70 09            [11] 2004 	add	hl,bc
   0D71 4E            [ 7] 2005 	ld	c, (hl)
   0D72 3A F0 9F      [13] 2006 	ld	a, (#_g_player + 0)
   0D75 91            [ 4] 2007 	sub	a, c
   0D76 20 17         [12] 2008 	jr	NZ,00110$
                           2009 ;src/game.c:556: return true;
   0D78 2E 01         [ 7] 2010 	ld	l, #0x01
   0D7A 18 15         [12] 2011 	jr	00111$
                           2012 ;src/game.c:559: case DIR_WEST:
   0D7C                    2013 00106$:
                           2014 ;src/game.c:560: if (g_enemies[enemy].loc == (g_player.y))
   0D7C 21 EC 9D      [10] 2015 	ld	hl,#_g_enemies+0+1
   0D7F 09            [11] 2016 	add	hl,bc
   0D80 4E            [ 7] 2017 	ld	c, (hl)
   0D81 3A F1 9F      [13] 2018 	ld	a, (#(_g_player + 0x0001) + 0)
   0D84 91            [ 4] 2019 	sub	a, c
   0D85 20 08         [12] 2020 	jr	NZ,00110$
                           2021 ;src/game.c:561: return true;
   0D87 2E 01         [ 7] 2022 	ld	l, #0x01
   0D89 18 06         [12] 2023 	jr	00111$
                           2024 ;src/game.c:563: default:
   0D8B                    2025 00109$:
                           2026 ;src/game.c:564: return false;
   0D8B 2E 00         [ 7] 2027 	ld	l, #0x00
   0D8D 18 02         [12] 2028 	jr	00111$
                           2029 ;src/game.c:565: }
   0D8F                    2030 00110$:
                           2031 ;src/game.c:567: return false;
   0D8F 2E 00         [ 7] 2032 	ld	l, #0x00
   0D91                    2033 00111$:
   0D91 DD E1         [14] 2034 	pop	ix
   0D93 C9            [10] 2035 	ret
                           2036 ;src/game.c:571: static void g_stage_clear(void) {
                           2037 ;	---------------------------------
                           2038 ; Function g_stage_clear
                           2039 ; ---------------------------------
   0D94                    2040 _g_stage_clear:
                           2041 ;src/game.c:574: bool kp = false;
   0D94 0E 00         [ 7] 2042 	ld	c, #0x00
                           2043 ;src/game.c:577: g_clock_on = false;
   0D96 21 84 A0      [10] 2044 	ld	hl,#_g_clock_on + 0
   0D99 36 00         [10] 2045 	ld	(hl), #0x00
                           2046 ;src/game.c:578: u_reset_clock();
   0D9B C5            [11] 2047 	push	bc
   0D9C CD 77 2F      [17] 2048 	call	_u_reset_clock
   0D9F C1            [10] 2049 	pop	bc
                           2050 ;src/game.c:579: g_clock_on = true;
   0DA0 21 84 A0      [10] 2051 	ld	hl,#_g_clock_on + 0
   0DA3 36 01         [10] 2052 	ld	(hl), #0x01
                           2053 ;src/game.c:582: u_clear_input();
   0DA5 C5            [11] 2054 	push	bc
   0DA6 CD 1D 2F      [17] 2055 	call	_u_clear_input
   0DA9 CD 1D 2F      [17] 2056 	call	_u_clear_input
   0DAC C1            [10] 2057 	pop	bc
                           2058 ;src/game.c:585: while ((!kp) && (g_clock.s < duration)) {
   0DAD                    2059 00102$:
   0DAD CB 41         [ 8] 2060 	bit	0, c
   0DAF 20 17         [12] 2061 	jr	NZ,00104$
   0DB1 2A 95 A2      [16] 2062 	ld	hl, (#(_g_clock + 0x0002) + 0)
   0DB4 7D            [ 4] 2063 	ld	a, l
   0DB5 D6 05         [ 7] 2064 	sub	a, #0x05
   0DB7 7C            [ 4] 2065 	ld	a, h
   0DB8 DE 00         [ 7] 2066 	sbc	a, #0x00
   0DBA 30 0C         [12] 2067 	jr	NC,00104$
                           2068 ;src/game.c:588: cpct_scanKeyboard();
   0DBC CD 2C 92      [17] 2069 	call	_cpct_scanKeyboard
                           2070 ;src/game.c:589: kp = cpct_isAnyKeyPressed();
   0DBF CD 60 90      [17] 2071 	call	_cpct_isAnyKeyPressed
   0DC2 AF            [ 4] 2072 	xor	a, a
   0DC3 BD            [ 4] 2073 	cp	a, l
   0DC4 17            [ 4] 2074 	rla
   0DC5 4F            [ 4] 2075 	ld	c, a
   0DC6 18 E5         [12] 2076 	jr	00102$
   0DC8                    2077 00104$:
                           2078 ;src/game.c:593: g_clock_on = false;
   0DC8 21 84 A0      [10] 2079 	ld	hl,#_g_clock_on + 0
   0DCB 36 00         [10] 2080 	ld	(hl), #0x00
                           2081 ;src/game.c:594: u_reset_clock();
   0DCD C3 77 2F      [10] 2082 	jp  _u_reset_clock
                           2083 ;src/game.c:598: static void g_pause(void) {
                           2084 ;	---------------------------------
                           2085 ; Function g_pause
                           2086 ; ---------------------------------
   0DD0                    2087 _g_pause:
                           2088 ;src/game.c:602: u_clear_input();
   0DD0 CD 1D 2F      [17] 2089 	call	_u_clear_input
                           2090 ;src/game.c:603: g_draw_pause();
   0DD3 CD 58 19      [17] 2091 	call	_g_draw_pause
                           2092 ;src/game.c:604: u_wait_for_key(Key_Space);
   0DD6 21 05 80      [10] 2093 	ld	hl, #0x8005
   0DD9 E5            [11] 2094 	push	hl
   0DDA CD C7 2A      [17] 2095 	call	_u_wait_for_key
   0DDD F1            [10] 2096 	pop	af
   0DDE C9            [10] 2097 	ret
                           2098 ;src/game.c:608: static bool g_move_player(const dir_t new_dir, bool *is_rot) {
                           2099 ;	---------------------------------
                           2100 ; Function g_move_player
                           2101 ; ---------------------------------
   0DDF                    2102 _g_move_player:
   0DDF DD E5         [15] 2103 	push	ix
   0DE1 DD 21 00 00   [14] 2104 	ld	ix,#0
   0DE5 DD 39         [15] 2105 	add	ix,sp
   0DE7 F5            [11] 2106 	push	af
                           2107 ;src/game.c:613: u_get_delta(new_dir, &dx, &dy);
   0DE8 21 00 00      [10] 2108 	ld	hl, #0x0000
   0DEB 39            [11] 2109 	add	hl, sp
   0DEC 4D            [ 4] 2110 	ld	c, l
   0DED 44            [ 4] 2111 	ld	b, h
   0DEE 21 01 00      [10] 2112 	ld	hl, #0x0001
   0DF1 39            [11] 2113 	add	hl, sp
   0DF2 C5            [11] 2114 	push	bc
   0DF3 E5            [11] 2115 	push	hl
   0DF4 DD 7E 04      [19] 2116 	ld	a, 4 (ix)
   0DF7 F5            [11] 2117 	push	af
   0DF8 33            [ 6] 2118 	inc	sp
   0DF9 CD 43 2E      [17] 2119 	call	_u_get_delta
   0DFC F1            [10] 2120 	pop	af
   0DFD F1            [10] 2121 	pop	af
   0DFE 33            [ 6] 2122 	inc	sp
                           2123 ;src/game.c:614: if (u_bounds_delta_check(g_player.x, g_player.y, dx, dy)) {
   0DFF 21 F1 9F      [10] 2124 	ld	hl, #(_g_player + 0x0001) + 0
   0E02 5E            [ 7] 2125 	ld	e, (hl)
   0E03 16 00         [ 7] 2126 	ld	d, #0x00
   0E05 21 F0 9F      [10] 2127 	ld	hl, #_g_player + 0
   0E08 4E            [ 7] 2128 	ld	c, (hl)
   0E09 06 00         [ 7] 2129 	ld	b, #0x00
   0E0B DD 66 FE      [19] 2130 	ld	h, -2 (ix)
   0E0E DD 6E FF      [19] 2131 	ld	l, -1 (ix)
   0E11 E5            [11] 2132 	push	hl
   0E12 D5            [11] 2133 	push	de
   0E13 C5            [11] 2134 	push	bc
   0E14 CD 77 2E      [17] 2135 	call	_u_bounds_delta_check
   0E17 F1            [10] 2136 	pop	af
   0E18 F1            [10] 2137 	pop	af
   0E19 F1            [10] 2138 	pop	af
   0E1A CB 45         [ 8] 2139 	bit	0, l
   0E1C 28 76         [12] 2140 	jr	Z,00104$
                           2141 ;src/game.c:617: r_px = g_player.x - 1;
   0E1E 3A F0 9F      [13] 2142 	ld	a, (#_g_player + 0)
   0E21 21 6E A0      [10] 2143 	ld	hl, #_r_px
   0E24 C6 FF         [ 7] 2144 	add	a, #0xff
   0E26 77            [ 7] 2145 	ld	(hl), a
                           2146 ;src/game.c:618: r_py = g_player.y - 1;
   0E27 3A F1 9F      [13] 2147 	ld	a, (#(_g_player + 0x0001) + 0)
   0E2A 21 6F A0      [10] 2148 	ld	hl, #_r_py
   0E2D C6 FF         [ 7] 2149 	add	a, #0xff
   0E2F 77            [ 7] 2150 	ld	(hl), a
                           2151 ;src/game.c:619: if (r_px < 0)
   0E30 FD 21 6E A0   [14] 2152 	ld	iy, #_r_px
   0E34 FD CB 00 7E   [20] 2153 	bit	7,0 (iy)
   0E38 28 04         [12] 2154 	jr	Z,00102$
                           2155 ;src/game.c:620: r_px = 0;
   0E3A FD 36 00 00   [19] 2156 	ld	0 (iy), #0x00
   0E3E                    2157 00102$:
                           2158 ;src/game.c:623: *is_rot = g_player.dir == new_dir;
   0E3E DD 4E 05      [19] 2159 	ld	c,5 (ix)
   0E41 DD 46 06      [19] 2160 	ld	b,6 (ix)
   0E44 21 F6 9F      [10] 2161 	ld	hl, #(_g_player + 0x0006) + 0
   0E47 DD 7E 04      [19] 2162 	ld	a,4 (ix)
   0E4A 96            [ 7] 2163 	sub	a,(hl)
   0E4B 20 04         [12] 2164 	jr	NZ,00116$
   0E4D 3E 01         [ 7] 2165 	ld	a,#0x01
   0E4F 18 01         [12] 2166 	jr	00117$
   0E51                    2167 00116$:
   0E51 AF            [ 4] 2168 	xor	a,a
   0E52                    2169 00117$:
   0E52 02            [ 7] 2170 	ld	(bc), a
                           2171 ;src/game.c:624: g_player.dir = new_dir;
   0E53 21 F6 9F      [10] 2172 	ld	hl, #(_g_player + 0x0006)
   0E56 DD 7E 04      [19] 2173 	ld	a, 4 (ix)
   0E59 77            [ 7] 2174 	ld	(hl), a
                           2175 ;src/game.c:625: g_player.px = g_player.x;
   0E5A 01 F2 9F      [10] 2176 	ld	bc, #_g_player + 2
   0E5D 3A F0 9F      [13] 2177 	ld	a, (#_g_player + 0)
   0E60 02            [ 7] 2178 	ld	(bc), a
                           2179 ;src/game.c:626: g_player.py = g_player.y;
   0E61 01 F3 9F      [10] 2180 	ld	bc, #_g_player + 3
   0E64 3A F1 9F      [13] 2181 	ld	a, (#(_g_player + 0x0001) + 0)
   0E67 02            [ 7] 2182 	ld	(bc), a
                           2183 ;src/game.c:627: g_player.x += dx;
   0E68 3A F0 9F      [13] 2184 	ld	a,(#_g_player + 0)
   0E6B DD 86 FF      [19] 2185 	add	a, -1 (ix)
   0E6E 4F            [ 4] 2186 	ld	c, a
   0E6F 21 F0 9F      [10] 2187 	ld	hl, #_g_player
   0E72 71            [ 7] 2188 	ld	(hl), c
                           2189 ;src/game.c:628: g_player.y += dy;
   0E73 3A F1 9F      [13] 2190 	ld	a,(#(_g_player + 0x0001) + 0)
   0E76 DD 86 FE      [19] 2191 	add	a, -2 (ix)
   0E79 5F            [ 4] 2192 	ld	e, a
   0E7A 21 F1 9F      [10] 2193 	ld	hl, #(_g_player + 0x0001)
   0E7D 73            [ 7] 2194 	ld	(hl), e
                           2195 ;src/game.c:629: g_player.sx = GRID_LOC_X + (g_player.x * GRID_P_W) + ADJ_PLAYER_PX;
   0E7E 79            [ 4] 2196 	ld	a, c
   0E7F 87            [ 4] 2197 	add	a, a
   0E80 81            [ 4] 2198 	add	a, c
   0E81 3C            [ 4] 2199 	inc	a
   0E82 32 F4 9F      [13] 2200 	ld	(#(_g_player + 0x0004)),a
                           2201 ;src/game.c:630: g_player.sy = GRID_LOC_Y + (g_player.y * GRID_P_H) + ADJ_PLAYER_PY;
   0E85 01 F5 9F      [10] 2202 	ld	bc, #_g_player + 5
   0E88 7B            [ 4] 2203 	ld	a, e
   0E89 87            [ 4] 2204 	add	a, a
   0E8A 87            [ 4] 2205 	add	a, a
   0E8B 83            [ 4] 2206 	add	a, e
   0E8C 87            [ 4] 2207 	add	a, a
   0E8D C6 0E         [ 7] 2208 	add	a, #0x0e
   0E8F 02            [ 7] 2209 	ld	(bc), a
                           2210 ;src/game.c:632: return true;
   0E90 2E 01         [ 7] 2211 	ld	l, #0x01
   0E92 18 02         [12] 2212 	jr	00106$
   0E94                    2213 00104$:
                           2214 ;src/game.c:634: return false;
   0E94 2E 00         [ 7] 2215 	ld	l, #0x00
   0E96                    2216 00106$:
   0E96 DD F9         [10] 2217 	ld	sp, ix
   0E98 DD E1         [14] 2218 	pop	ix
   0E9A C9            [10] 2219 	ret
                           2220 ;src/game.c:638: static void g_reset_enemies(void) {
                           2221 ;	---------------------------------
                           2222 ; Function g_reset_enemies
                           2223 ; ---------------------------------
   0E9B                    2224 _g_reset_enemies:
   0E9B DD E5         [15] 2225 	push	ix
   0E9D DD 21 00 00   [14] 2226 	ld	ix,#0
   0EA1 DD 39         [15] 2227 	add	ix,sp
   0EA3 21 DE FF      [10] 2228 	ld	hl, #-34
   0EA6 39            [11] 2229 	add	hl, sp
   0EA7 F9            [ 6] 2230 	ld	sp, hl
                           2231 ;src/game.c:641: const i8 e_dt[4][2] = {{1, 0}, {0, 1}, {-1, 0}, {0, -1}};
   0EA8 21 11 00      [10] 2232 	ld	hl, #0x0011
   0EAB 39            [11] 2233 	add	hl, sp
   0EAC 36 01         [10] 2234 	ld	(hl), #0x01
   0EAE 21 12 00      [10] 2235 	ld	hl, #0x0012
   0EB1 39            [11] 2236 	add	hl, sp
   0EB2 36 00         [10] 2237 	ld	(hl), #0x00
   0EB4 21 11 00      [10] 2238 	ld	hl, #0x0011
   0EB7 39            [11] 2239 	add	hl, sp
   0EB8 4D            [ 4] 2240 	ld	c, l
   0EB9 44            [ 4] 2241 	ld	b, h
   0EBA 59            [ 4] 2242 	ld	e, c
   0EBB 50            [ 4] 2243 	ld	d, b
   0EBC 13            [ 6] 2244 	inc	de
   0EBD 13            [ 6] 2245 	inc	de
   0EBE AF            [ 4] 2246 	xor	a, a
   0EBF 12            [ 7] 2247 	ld	(de), a
   0EC0 69            [ 4] 2248 	ld	l, c
   0EC1 60            [ 4] 2249 	ld	h, b
   0EC2 23            [ 6] 2250 	inc	hl
   0EC3 23            [ 6] 2251 	inc	hl
   0EC4 23            [ 6] 2252 	inc	hl
   0EC5 36 01         [10] 2253 	ld	(hl), #0x01
   0EC7 21 04 00      [10] 2254 	ld	hl, #0x0004
   0ECA 09            [11] 2255 	add	hl, bc
   0ECB 36 FF         [10] 2256 	ld	(hl), #0xff
   0ECD 21 05 00      [10] 2257 	ld	hl, #0x0005
   0ED0 09            [11] 2258 	add	hl, bc
   0ED1 36 00         [10] 2259 	ld	(hl), #0x00
   0ED3 21 06 00      [10] 2260 	ld	hl, #0x0006
   0ED6 09            [11] 2261 	add	hl, bc
   0ED7 36 00         [10] 2262 	ld	(hl), #0x00
   0ED9 21 07 00      [10] 2263 	ld	hl, #0x0007
   0EDC 09            [11] 2264 	add	hl, bc
   0EDD 36 FF         [10] 2265 	ld	(hl), #0xff
                           2266 ;src/game.c:642: const i8 b_dt[4][2] = {{0, 1}, {-1, -0}, {0, -1}, {1, 0}};
   0EDF 21 01 00      [10] 2267 	ld	hl, #0x0001
   0EE2 39            [11] 2268 	add	hl, sp
   0EE3 36 00         [10] 2269 	ld	(hl), #0x00
   0EE5 21 02 00      [10] 2270 	ld	hl, #0x0002
   0EE8 39            [11] 2271 	add	hl, sp
   0EE9 36 01         [10] 2272 	ld	(hl), #0x01
   0EEB 21 01 00      [10] 2273 	ld	hl, #0x0001
   0EEE 39            [11] 2274 	add	hl, sp
   0EEF 5D            [ 4] 2275 	ld	e,l
   0EF0 54            [ 4] 2276 	ld	d,h
   0EF1 23            [ 6] 2277 	inc	hl
   0EF2 23            [ 6] 2278 	inc	hl
   0EF3 36 FF         [10] 2279 	ld	(hl), #0xff
   0EF5 6B            [ 4] 2280 	ld	l, e
   0EF6 62            [ 4] 2281 	ld	h, d
   0EF7 23            [ 6] 2282 	inc	hl
   0EF8 23            [ 6] 2283 	inc	hl
   0EF9 23            [ 6] 2284 	inc	hl
   0EFA 36 00         [10] 2285 	ld	(hl), #0x00
   0EFC 21 04 00      [10] 2286 	ld	hl, #0x0004
   0EFF 19            [11] 2287 	add	hl, de
   0F00 36 00         [10] 2288 	ld	(hl), #0x00
   0F02 21 05 00      [10] 2289 	ld	hl, #0x0005
   0F05 19            [11] 2290 	add	hl, de
   0F06 36 FF         [10] 2291 	ld	(hl), #0xff
   0F08 21 06 00      [10] 2292 	ld	hl, #0x0006
   0F0B 19            [11] 2293 	add	hl, de
   0F0C 36 01         [10] 2294 	ld	(hl), #0x01
   0F0E 21 07 00      [10] 2295 	ld	hl, #0x0007
   0F11 19            [11] 2296 	add	hl, de
   0F12 36 00         [10] 2297 	ld	(hl), #0x00
                           2298 ;src/game.c:643: const u8 bounds[4][2] = {{0, GRID_U_W - 1},
   0F14 21 09 00      [10] 2299 	ld	hl, #0x0009
   0F17 39            [11] 2300 	add	hl, sp
   0F18 36 00         [10] 2301 	ld	(hl), #0x00
   0F1A 21 0A 00      [10] 2302 	ld	hl, #0x000a
   0F1D 39            [11] 2303 	add	hl, sp
   0F1E 36 18         [10] 2304 	ld	(hl), #0x18
   0F20 21 09 00      [10] 2305 	ld	hl, #0x0009
   0F23 39            [11] 2306 	add	hl, sp
   0F24 DD 75 F9      [19] 2307 	ld	-7 (ix), l
   0F27 DD 74 FA      [19] 2308 	ld	-6 (ix), h
   0F2A 23            [ 6] 2309 	inc	hl
   0F2B 23            [ 6] 2310 	inc	hl
   0F2C 36 00         [10] 2311 	ld	(hl), #0x00
   0F2E DD 6E F9      [19] 2312 	ld	l,-7 (ix)
   0F31 DD 66 FA      [19] 2313 	ld	h,-6 (ix)
   0F34 23            [ 6] 2314 	inc	hl
   0F35 23            [ 6] 2315 	inc	hl
   0F36 23            [ 6] 2316 	inc	hl
   0F37 36 10         [10] 2317 	ld	(hl), #0x10
   0F39 DD 7E F9      [19] 2318 	ld	a, -7 (ix)
   0F3C C6 04         [ 7] 2319 	add	a, #0x04
   0F3E 6F            [ 4] 2320 	ld	l, a
   0F3F DD 7E FA      [19] 2321 	ld	a, -6 (ix)
   0F42 CE 00         [ 7] 2322 	adc	a, #0x00
   0F44 67            [ 4] 2323 	ld	h, a
   0F45 36 00         [10] 2324 	ld	(hl), #0x00
   0F47 DD 7E F9      [19] 2325 	ld	a, -7 (ix)
   0F4A C6 05         [ 7] 2326 	add	a, #0x05
   0F4C 6F            [ 4] 2327 	ld	l, a
   0F4D DD 7E FA      [19] 2328 	ld	a, -6 (ix)
   0F50 CE 00         [ 7] 2329 	adc	a, #0x00
   0F52 67            [ 4] 2330 	ld	h, a
   0F53 36 18         [10] 2331 	ld	(hl), #0x18
   0F55 DD 7E F9      [19] 2332 	ld	a, -7 (ix)
   0F58 C6 06         [ 7] 2333 	add	a, #0x06
   0F5A 6F            [ 4] 2334 	ld	l, a
   0F5B DD 7E FA      [19] 2335 	ld	a, -6 (ix)
   0F5E CE 00         [ 7] 2336 	adc	a, #0x00
   0F60 67            [ 4] 2337 	ld	h, a
   0F61 36 00         [10] 2338 	ld	(hl), #0x00
   0F63 DD 7E F9      [19] 2339 	ld	a, -7 (ix)
   0F66 C6 07         [ 7] 2340 	add	a, #0x07
   0F68 6F            [ 4] 2341 	ld	l, a
   0F69 DD 7E FA      [19] 2342 	ld	a, -6 (ix)
   0F6C CE 00         [ 7] 2343 	adc	a, #0x00
   0F6E 67            [ 4] 2344 	ld	h, a
   0F6F 36 10         [10] 2345 	ld	(hl), #0x10
                           2346 ;src/game.c:649: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   0F71 DD 36 DE 00   [19] 2347 	ld	-34 (ix), #0x00
   0F75                    2348 00104$:
   0F75 3E 03         [ 7] 2349 	ld	a, #0x03
   0F77 DD 96 DE      [19] 2350 	sub	a, -34 (ix)
   0F7A E2 7F 0F      [10] 2351 	jp	PO, 00135$
   0F7D EE 80         [ 7] 2352 	xor	a, #0x80
   0F7F                    2353 00135$:
   0F7F FA 78 10      [10] 2354 	jp	M, 00101$
                           2355 ;src/game.c:650: g_enemies[i].side = i;
   0F82 DD 7E DE      [19] 2356 	ld	a, -34 (ix)
   0F85 DD 77 F7      [19] 2357 	ld	-9 (ix), a
   0F88 DD 7E DE      [19] 2358 	ld	a, -34 (ix)
   0F8B 17            [ 4] 2359 	rla
   0F8C 9F            [ 4] 2360 	sbc	a, a
   0F8D DD 77 F8      [19] 2361 	ld	-8 (ix), a
   0F90 DD 6E F7      [19] 2362 	ld	l,-9 (ix)
   0F93 DD 66 F8      [19] 2363 	ld	h,-8 (ix)
   0F96 29            [11] 2364 	add	hl, hl
   0F97 29            [11] 2365 	add	hl, hl
   0F98 29            [11] 2366 	add	hl, hl
   0F99 3E EB         [ 7] 2367 	ld	a, #<(_g_enemies)
   0F9B 85            [ 4] 2368 	add	a, l
   0F9C DD 77 FE      [19] 2369 	ld	-2 (ix), a
   0F9F 3E 9D         [ 7] 2370 	ld	a, #>(_g_enemies)
   0FA1 8C            [ 4] 2371 	adc	a, h
   0FA2 DD 77 FF      [19] 2372 	ld	-1 (ix), a
   0FA5 DD 6E FE      [19] 2373 	ld	l,-2 (ix)
   0FA8 DD 66 FF      [19] 2374 	ld	h,-1 (ix)
   0FAB DD 7E DE      [19] 2375 	ld	a, -34 (ix)
   0FAE 77            [ 7] 2376 	ld	(hl), a
                           2377 ;src/game.c:651: g_enemies[i].dx = e_dt[i][0];
   0FAF E5            [11] 2378 	push	hl
   0FB0 DD 6E FE      [19] 2379 	ld	l, -2 (ix)
   0FB3 DD 66 FF      [19] 2380 	ld	h, -1 (ix)
   0FB6 23            [ 6] 2381 	inc	hl
   0FB7 23            [ 6] 2382 	inc	hl
   0FB8 23            [ 6] 2383 	inc	hl
   0FB9 E5            [11] 2384 	push	hl
   0FBA FD E1         [14] 2385 	pop	iy
   0FBC E1            [10] 2386 	pop	hl
   0FBD DD CB F7 26   [23] 2387 	sla	-9 (ix)
   0FC1 DD CB F8 16   [23] 2388 	rl	-8 (ix)
   0FC5 DD 6E F7      [19] 2389 	ld	l,-9 (ix)
   0FC8 DD 66 F8      [19] 2390 	ld	h,-8 (ix)
   0FCB 09            [11] 2391 	add	hl, bc
   0FCC 7E            [ 7] 2392 	ld	a, (hl)
   0FCD FD 77 00      [19] 2393 	ld	0 (iy), a
                           2394 ;src/game.c:652: g_enemies[i].dy = e_dt[i][1];
   0FD0 FD 21 04 00   [14] 2395 	ld	iy, #0x0004
   0FD4 C5            [11] 2396 	push	bc
   0FD5 DD 4E FE      [19] 2397 	ld	c,-2 (ix)
   0FD8 DD 46 FF      [19] 2398 	ld	b,-1 (ix)
   0FDB FD 09         [15] 2399 	add	iy, bc
   0FDD C1            [10] 2400 	pop	bc
   0FDE 23            [ 6] 2401 	inc	hl
   0FDF 6E            [ 7] 2402 	ld	l, (hl)
   0FE0 FD 75 00      [19] 2403 	ld	0 (iy), l
                           2404 ;src/game.c:653: g_enemies[i].fired = false;
   0FE3 DD 7E FE      [19] 2405 	ld	a, -2 (ix)
   0FE6 C6 07         [ 7] 2406 	add	a, #0x07
   0FE8 6F            [ 4] 2407 	ld	l, a
   0FE9 DD 7E FF      [19] 2408 	ld	a, -1 (ix)
   0FEC CE 00         [ 7] 2409 	adc	a, #0x00
   0FEE 67            [ 4] 2410 	ld	h, a
   0FEF 36 00         [10] 2411 	ld	(hl), #0x00
                           2412 ;src/game.c:654: g_enemies[i].min = bounds[i][0];
   0FF1 FD 21 06 00   [14] 2413 	ld	iy, #0x0006
   0FF5 C5            [11] 2414 	push	bc
   0FF6 DD 4E FE      [19] 2415 	ld	c,-2 (ix)
   0FF9 DD 46 FF      [19] 2416 	ld	b,-1 (ix)
   0FFC FD 09         [15] 2417 	add	iy, bc
   0FFE C1            [10] 2418 	pop	bc
   0FFF DD 7E F9      [19] 2419 	ld	a, -7 (ix)
   1002 DD 86 F7      [19] 2420 	add	a, -9 (ix)
   1005 6F            [ 4] 2421 	ld	l, a
   1006 DD 7E FA      [19] 2422 	ld	a, -6 (ix)
   1009 DD 8E F8      [19] 2423 	adc	a, -8 (ix)
   100C 67            [ 4] 2424 	ld	h, a
   100D 7E            [ 7] 2425 	ld	a, (hl)
   100E FD 77 00      [19] 2426 	ld	0 (iy), a
                           2427 ;src/game.c:655: g_enemies[i].max = bounds[i][1];
   1011 DD 7E FE      [19] 2428 	ld	a, -2 (ix)
   1014 C6 05         [ 7] 2429 	add	a, #0x05
   1016 DD 77 F7      [19] 2430 	ld	-9 (ix), a
   1019 DD 7E FF      [19] 2431 	ld	a, -1 (ix)
   101C CE 00         [ 7] 2432 	adc	a, #0x00
   101E DD 77 F8      [19] 2433 	ld	-8 (ix), a
   1021 23            [ 6] 2434 	inc	hl
   1022 7E            [ 7] 2435 	ld	a, (hl)
   1023 DD 6E F7      [19] 2436 	ld	l,-9 (ix)
   1026 DD 66 F8      [19] 2437 	ld	h,-8 (ix)
   1029 77            [ 7] 2438 	ld	(hl), a
                           2439 ;src/game.c:656: g_enemies[i].loc =
   102A DD 7E FE      [19] 2440 	ld	a, -2 (ix)
   102D C6 01         [ 7] 2441 	add	a, #0x01
   102F DD 77 FC      [19] 2442 	ld	-4 (ix), a
   1032 DD 7E FF      [19] 2443 	ld	a, -1 (ix)
   1035 CE 00         [ 7] 2444 	adc	a, #0x00
   1037 DD 77 FD      [19] 2445 	ld	-3 (ix), a
                           2446 ;src/game.c:657: i <= DIR_EAST ? g_enemies[i].min + 1 : g_enemies[i].max - 1;
   103A 3E 01         [ 7] 2447 	ld	a, #0x01
   103C DD 96 DE      [19] 2448 	sub	a, -34 (ix)
   103F E2 44 10      [10] 2449 	jp	PO, 00138$
   1042 EE 80         [ 7] 2450 	xor	a, #0x80
   1044                    2451 00138$:
   1044 FA 50 10      [10] 2452 	jp	M, 00111$
   1047 FD 7E 00      [19] 2453 	ld	a, 0 (iy)
   104A 3C            [ 4] 2454 	inc	a
   104B DD 77 FB      [19] 2455 	ld	-5 (ix), a
   104E 18 0C         [12] 2456 	jr	00112$
   1050                    2457 00111$:
   1050 DD 6E F7      [19] 2458 	ld	l,-9 (ix)
   1053 DD 66 F8      [19] 2459 	ld	h,-8 (ix)
   1056 7E            [ 7] 2460 	ld	a, (hl)
   1057 C6 FF         [ 7] 2461 	add	a, #0xff
   1059 DD 77 FB      [19] 2462 	ld	-5 (ix), a
   105C                    2463 00112$:
   105C DD 6E FC      [19] 2464 	ld	l,-4 (ix)
   105F DD 66 FD      [19] 2465 	ld	h,-3 (ix)
   1062 DD 7E FB      [19] 2466 	ld	a, -5 (ix)
   1065 77            [ 7] 2467 	ld	(hl), a
                           2468 ;src/game.c:658: g_enemies[i].prev = g_enemies[i].loc;
   1066 DD 6E FE      [19] 2469 	ld	l,-2 (ix)
   1069 DD 66 FF      [19] 2470 	ld	h,-1 (ix)
   106C 23            [ 6] 2471 	inc	hl
   106D 23            [ 6] 2472 	inc	hl
   106E DD 7E FB      [19] 2473 	ld	a, -5 (ix)
   1071 77            [ 7] 2474 	ld	(hl), a
                           2475 ;src/game.c:649: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1072 DD 34 DE      [23] 2476 	inc	-34 (ix)
   1075 C3 75 0F      [10] 2477 	jp	00104$
   1078                    2478 00101$:
                           2479 ;src/game.c:662: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1078 DD 36 DE 00   [19] 2480 	ld	-34 (ix), #0x00
   107C                    2481 00107$:
   107C 3E 03         [ 7] 2482 	ld	a, #0x03
   107E DD 96 DE      [19] 2483 	sub	a, -34 (ix)
   1081 E2 86 10      [10] 2484 	jp	PO, 00139$
   1084 EE 80         [ 7] 2485 	xor	a, #0x80
   1086                    2486 00139$:
   1086 FA 14 11      [10] 2487 	jp	M, 00102$
                           2488 ;src/game.c:663: g_bolts[i].side = i;
   1089 DD 4E DE      [19] 2489 	ld	c, -34 (ix)
   108C 79            [ 4] 2490 	ld	a, c
   108D CB 07         [ 8] 2491 	rlc	a
   108F 9F            [ 4] 2492 	sbc	a, a
   1090 47            [ 4] 2493 	ld	b, a
   1091 69            [ 4] 2494 	ld	l, c
   1092 60            [ 4] 2495 	ld	h, b
   1093 29            [11] 2496 	add	hl, hl
   1094 09            [11] 2497 	add	hl, bc
   1095 29            [11] 2498 	add	hl, hl
   1096 09            [11] 2499 	add	hl, bc
   1097 29            [11] 2500 	add	hl, hl
   1098 3E 0B         [ 7] 2501 	ld	a, #<(_g_bolts)
   109A 85            [ 4] 2502 	add	a, l
   109B 4F            [ 4] 2503 	ld	c, a
   109C 3E 9E         [ 7] 2504 	ld	a, #>(_g_bolts)
   109E 8C            [ 4] 2505 	adc	a, h
   109F 47            [ 4] 2506 	ld	b, a
   10A0 DD 7E DE      [19] 2507 	ld	a, -34 (ix)
   10A3 02            [ 7] 2508 	ld	(bc), a
                           2509 ;src/game.c:664: g_bolts[i].x = 0;
   10A4 69            [ 4] 2510 	ld	l, c
   10A5 60            [ 4] 2511 	ld	h, b
   10A6 23            [ 6] 2512 	inc	hl
   10A7 36 00         [10] 2513 	ld	(hl), #0x00
                           2514 ;src/game.c:665: g_bolts[i].y = 0;
   10A9 C5            [11] 2515 	push	bc
   10AA FD E1         [14] 2516 	pop	iy
   10AC FD 23         [10] 2517 	inc	iy
   10AE FD 23         [10] 2518 	inc	iy
   10B0 FD 36 00 00   [19] 2519 	ld	0 (iy), #0x00
                           2520 ;src/game.c:666: g_bolts[i].px = g_bolts[i].x;
   10B4 79            [ 4] 2521 	ld	a, c
   10B5 C6 03         [ 7] 2522 	add	a, #0x03
   10B7 DD 77 FC      [19] 2523 	ld	-4 (ix), a
   10BA 78            [ 4] 2524 	ld	a, b
   10BB CE 00         [ 7] 2525 	adc	a, #0x00
   10BD DD 77 FD      [19] 2526 	ld	-3 (ix), a
   10C0 7E            [ 7] 2527 	ld	a, (hl)
   10C1 DD 6E FC      [19] 2528 	ld	l,-4 (ix)
   10C4 DD 66 FD      [19] 2529 	ld	h,-3 (ix)
   10C7 77            [ 7] 2530 	ld	(hl), a
                           2531 ;src/game.c:667: g_bolts[i].py = g_bolts[i].y;
   10C8 21 04 00      [10] 2532 	ld	hl, #0x0004
   10CB 09            [11] 2533 	add	hl,bc
   10CC DD 75 FC      [19] 2534 	ld	-4 (ix), l
   10CF DD 74 FD      [19] 2535 	ld	-3 (ix), h
   10D2 FD 7E 00      [19] 2536 	ld	a, 0 (iy)
   10D5 DD 6E FC      [19] 2537 	ld	l,-4 (ix)
   10D8 DD 66 FD      [19] 2538 	ld	h,-3 (ix)
   10DB 77            [ 7] 2539 	ld	(hl), a
                           2540 ;src/game.c:668: g_bolts[i].active = false;
   10DC 21 05 00      [10] 2541 	ld	hl, #0x0005
   10DF 09            [11] 2542 	add	hl, bc
   10E0 36 00         [10] 2543 	ld	(hl), #0x00
                           2544 ;src/game.c:669: g_bolts[i].dc = false;
   10E2 21 0B 00      [10] 2545 	ld	hl, #0x000b
   10E5 09            [11] 2546 	add	hl, bc
   10E6 36 00         [10] 2547 	ld	(hl), #0x00
                           2548 ;src/game.c:670: g_bolts[i].dp = false;
   10E8 21 08 00      [10] 2549 	ld	hl, #0x0008
   10EB 09            [11] 2550 	add	hl, bc
   10EC 36 00         [10] 2551 	ld	(hl), #0x00
                           2552 ;src/game.c:671: g_bolts[i].dx = b_dt[i][0];
   10EE FD 21 06 00   [14] 2553 	ld	iy, #0x0006
   10F2 FD 09         [15] 2554 	add	iy, bc
   10F4 DD 6E DE      [19] 2555 	ld	l, -34 (ix)
   10F7 DD 7E DE      [19] 2556 	ld	a, -34 (ix)
   10FA 17            [ 4] 2557 	rla
   10FB 9F            [ 4] 2558 	sbc	a, a
   10FC 67            [ 4] 2559 	ld	h, a
   10FD 29            [11] 2560 	add	hl, hl
   10FE 19            [11] 2561 	add	hl, de
   10FF 7E            [ 7] 2562 	ld	a, (hl)
   1100 FD 77 00      [19] 2563 	ld	0 (iy), a
                           2564 ;src/game.c:672: g_bolts[i].dy = b_dt[i][1];
   1103 79            [ 4] 2565 	ld	a, c
   1104 C6 07         [ 7] 2566 	add	a, #0x07
   1106 4F            [ 4] 2567 	ld	c, a
   1107 78            [ 4] 2568 	ld	a, b
   1108 CE 00         [ 7] 2569 	adc	a, #0x00
   110A 47            [ 4] 2570 	ld	b, a
   110B 23            [ 6] 2571 	inc	hl
   110C 7E            [ 7] 2572 	ld	a, (hl)
   110D 02            [ 7] 2573 	ld	(bc), a
                           2574 ;src/game.c:662: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   110E DD 34 DE      [23] 2575 	inc	-34 (ix)
   1111 C3 7C 10      [10] 2576 	jp	00107$
   1114                    2577 00102$:
                           2578 ;src/game.c:675: g_bolt_count = 0;
   1114 21 8E A2      [10] 2579 	ld	hl,#_g_bolt_count + 0
   1117 36 00         [10] 2580 	ld	(hl), #0x00
   1119 DD F9         [10] 2581 	ld	sp, ix
   111B DD E1         [14] 2582 	pop	ix
   111D C9            [10] 2583 	ret
                           2584 ;src/game.c:679: static bool g_move_enemies(void) {
                           2585 ;	---------------------------------
                           2586 ; Function g_move_enemies
                           2587 ; ---------------------------------
   111E                    2588 _g_move_enemies:
   111E DD E5         [15] 2589 	push	ix
   1120 DD 21 00 00   [14] 2590 	ld	ix,#0
   1124 DD 39         [15] 2591 	add	ix,sp
   1126 21 E7 FF      [10] 2592 	ld	hl, #-25
   1129 39            [11] 2593 	add	hl, sp
   112A F9            [ 6] 2594 	ld	sp, hl
                           2595 ;src/game.c:682: bool result = false;
   112B DD 36 E8 00   [19] 2596 	ld	-24 (ix), #0x00
                           2597 ;src/game.c:685: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   112F DD 36 E7 00   [19] 2598 	ld	-25 (ix), #0x00
   1133                    2599 00119$:
   1133 3E 03         [ 7] 2600 	ld	a, #0x03
   1135 DD 96 E7      [19] 2601 	sub	a, -25 (ix)
   1138 E2 3D 11      [10] 2602 	jp	PO, 00156$
   113B EE 80         [ 7] 2603 	xor	a, #0x80
   113D                    2604 00156$:
   113D FA 8D 13      [10] 2605 	jp	M, 00117$
                           2606 ;src/game.c:688: if (!g_enemies[i].fired) {
   1140 DD 7E E7      [19] 2607 	ld	a, -25 (ix)
   1143 DD 77 F6      [19] 2608 	ld	-10 (ix), a
   1146 DD 7E E7      [19] 2609 	ld	a, -25 (ix)
   1149 17            [ 4] 2610 	rla
   114A 9F            [ 4] 2611 	sbc	a, a
   114B DD 77 F7      [19] 2612 	ld	-9 (ix), a
   114E 3E 04         [ 7] 2613 	ld	a, #0x03+1
   1150 18 08         [12] 2614 	jr	00158$
   1152                    2615 00157$:
   1152 DD CB F6 26   [23] 2616 	sla	-10 (ix)
   1156 DD CB F7 16   [23] 2617 	rl	-9 (ix)
   115A                    2618 00158$:
   115A 3D            [ 4] 2619 	dec	a
   115B 20 F5         [12] 2620 	jr	NZ,00157$
   115D 3E EB         [ 7] 2621 	ld	a, #<(_g_enemies)
   115F DD 86 F6      [19] 2622 	add	a, -10 (ix)
   1162 DD 77 F6      [19] 2623 	ld	-10 (ix), a
   1165 3E 9D         [ 7] 2624 	ld	a, #>(_g_enemies)
   1167 DD 8E F7      [19] 2625 	adc	a, -9 (ix)
   116A DD 77 F7      [19] 2626 	ld	-9 (ix), a
   116D DD 7E F6      [19] 2627 	ld	a, -10 (ix)
   1170 DD 77 F4      [19] 2628 	ld	-12 (ix), a
   1173 DD 7E F7      [19] 2629 	ld	a, -9 (ix)
   1176 DD 77 F5      [19] 2630 	ld	-11 (ix), a
   1179 DD 6E F4      [19] 2631 	ld	l,-12 (ix)
   117C DD 66 F5      [19] 2632 	ld	h,-11 (ix)
   117F 11 07 00      [10] 2633 	ld	de, #0x0007
   1182 19            [11] 2634 	add	hl, de
   1183 7E            [ 7] 2635 	ld	a, (hl)
   1184 DD 77 F4      [19] 2636 	ld	-12 (ix), a
                           2637 ;src/game.c:699: g_enemies[i].prev = g_enemies[i].loc;
   1187 DD 7E F6      [19] 2638 	ld	a, -10 (ix)
   118A C6 01         [ 7] 2639 	add	a, #0x01
   118C DD 77 F2      [19] 2640 	ld	-14 (ix), a
   118F DD 7E F7      [19] 2641 	ld	a, -9 (ix)
   1192 CE 00         [ 7] 2642 	adc	a, #0x00
   1194 DD 77 F3      [19] 2643 	ld	-13 (ix), a
                           2644 ;src/game.c:691: loc = g_enemies[i].loc + g_enemies[i].dx;
   1197 DD 6E F2      [19] 2645 	ld	l,-14 (ix)
   119A DD 66 F3      [19] 2646 	ld	h,-13 (ix)
   119D 7E            [ 7] 2647 	ld	a, (hl)
   119E DD 77 F1      [19] 2648 	ld	-15 (ix), a
                           2649 ;src/game.c:699: g_enemies[i].prev = g_enemies[i].loc;
   11A1 DD 7E F6      [19] 2650 	ld	a, -10 (ix)
   11A4 C6 02         [ 7] 2651 	add	a, #0x02
   11A6 DD 77 EF      [19] 2652 	ld	-17 (ix), a
   11A9 DD 7E F7      [19] 2653 	ld	a, -9 (ix)
   11AC CE 00         [ 7] 2654 	adc	a, #0x00
   11AE DD 77 F0      [19] 2655 	ld	-16 (ix), a
                           2656 ;src/game.c:688: if (!g_enemies[i].fired) {
   11B1 DD CB F4 46   [20] 2657 	bit	0, -12 (ix)
   11B5 C2 7D 13      [10] 2658 	jp	NZ, 00115$
                           2659 ;src/game.c:690: if (i % 2 == 0) {
   11B8 3E 02         [ 7] 2660 	ld	a, #0x02
   11BA F5            [11] 2661 	push	af
   11BB 33            [ 6] 2662 	inc	sp
   11BC DD 7E E7      [19] 2663 	ld	a, -25 (ix)
   11BF F5            [11] 2664 	push	af
   11C0 33            [ 6] 2665 	inc	sp
                           2666 ;src/game.c:692: if (loc < g_enemies[i].min) {
   11C1 CD 31 8D      [17] 2667 	call	__moduschar
   11C4 F1            [10] 2668 	pop	af
   11C5 DD 75 F4      [19] 2669 	ld	-12 (ix), l
   11C8 DD 7E F6      [19] 2670 	ld	a, -10 (ix)
   11CB DD 77 ED      [19] 2671 	ld	-19 (ix), a
   11CE DD 7E F7      [19] 2672 	ld	a, -9 (ix)
   11D1 DD 77 EE      [19] 2673 	ld	-18 (ix), a
                           2674 ;src/game.c:695: } else if (loc > g_enemies[i].max) {
   11D4 DD 7E F6      [19] 2675 	ld	a, -10 (ix)
   11D7 C6 05         [ 7] 2676 	add	a, #0x05
   11D9 DD 77 EB      [19] 2677 	ld	-21 (ix), a
   11DC DD 7E F7      [19] 2678 	ld	a, -9 (ix)
   11DF CE 00         [ 7] 2679 	adc	a, #0x00
   11E1 DD 77 EC      [19] 2680 	ld	-20 (ix), a
                           2681 ;src/game.c:692: if (loc < g_enemies[i].min) {
   11E4 DD 6E ED      [19] 2682 	ld	l,-19 (ix)
   11E7 DD 66 EE      [19] 2683 	ld	h,-18 (ix)
   11EA 11 06 00      [10] 2684 	ld	de, #0x0006
   11ED 19            [11] 2685 	add	hl, de
   11EE 7E            [ 7] 2686 	ld	a, (hl)
   11EF DD 77 ED      [19] 2687 	ld	-19 (ix), a
                           2688 ;src/game.c:691: loc = g_enemies[i].loc + g_enemies[i].dx;
   11F2 DD 7E F1      [19] 2689 	ld	a, -15 (ix)
   11F5 DD 77 FE      [19] 2690 	ld	-2 (ix), a
   11F8 DD 36 FF 00   [19] 2691 	ld	-1 (ix), #0x00
                           2692 ;src/game.c:692: if (loc < g_enemies[i].min) {
   11FC DD 7E ED      [19] 2693 	ld	a, -19 (ix)
   11FF DD 77 ED      [19] 2694 	ld	-19 (ix), a
   1202 DD 36 EE 00   [19] 2695 	ld	-18 (ix), #0x00
                           2696 ;src/game.c:690: if (i % 2 == 0) {
   1206 DD 7E F4      [19] 2697 	ld	a, -12 (ix)
   1209 B7            [ 4] 2698 	or	a, a
   120A C2 C2 12      [10] 2699 	jp	NZ, 00112$
                           2700 ;src/game.c:691: loc = g_enemies[i].loc + g_enemies[i].dx;
   120D DD 7E F6      [19] 2701 	ld	a, -10 (ix)
   1210 C6 03         [ 7] 2702 	add	a, #0x03
   1212 DD 77 F4      [19] 2703 	ld	-12 (ix), a
   1215 DD 7E F7      [19] 2704 	ld	a, -9 (ix)
   1218 CE 00         [ 7] 2705 	adc	a, #0x00
   121A DD 77 F5      [19] 2706 	ld	-11 (ix), a
   121D DD 6E F4      [19] 2707 	ld	l,-12 (ix)
   1220 DD 66 F5      [19] 2708 	ld	h,-11 (ix)
   1223 4E            [ 7] 2709 	ld	c, (hl)
   1224 79            [ 4] 2710 	ld	a,c
   1225 5F            [ 4] 2711 	ld	e,a
   1226 17            [ 4] 2712 	rla
   1227 9F            [ 4] 2713 	sbc	a, a
   1228 57            [ 4] 2714 	ld	d, a
   1229 DD 7E FE      [19] 2715 	ld	a, -2 (ix)
   122C 83            [ 4] 2716 	add	a, e
   122D DD 77 FC      [19] 2717 	ld	-4 (ix), a
   1230 DD 7E FF      [19] 2718 	ld	a, -1 (ix)
   1233 8A            [ 4] 2719 	adc	a, d
   1234 DD 77 FD      [19] 2720 	ld	-3 (ix), a
                           2721 ;src/game.c:694: g_enemies[i].dx = -g_enemies[i].dx;
   1237 AF            [ 4] 2722 	xor	a, a
   1238 91            [ 4] 2723 	sub	a, c
   1239 DD 77 FB      [19] 2724 	ld	-5 (ix), a
                           2725 ;src/game.c:692: if (loc < g_enemies[i].min) {
   123C DD 7E FC      [19] 2726 	ld	a, -4 (ix)
   123F DD 96 ED      [19] 2727 	sub	a, -19 (ix)
   1242 DD 7E FD      [19] 2728 	ld	a, -3 (ix)
   1245 DD 9E EE      [19] 2729 	sbc	a, -18 (ix)
   1248 E2 4D 12      [10] 2730 	jp	PO, 00159$
   124B EE 80         [ 7] 2731 	xor	a, #0x80
   124D                    2732 00159$:
   124D F2 68 12      [10] 2733 	jp	P, 00104$
                           2734 ;src/game.c:693: loc = g_enemies[i].min;
   1250 DD 7E ED      [19] 2735 	ld	a, -19 (ix)
   1253 DD 77 FC      [19] 2736 	ld	-4 (ix), a
   1256 DD 7E EE      [19] 2737 	ld	a, -18 (ix)
   1259 DD 77 FD      [19] 2738 	ld	-3 (ix), a
                           2739 ;src/game.c:694: g_enemies[i].dx = -g_enemies[i].dx;
   125C DD 6E F4      [19] 2740 	ld	l,-12 (ix)
   125F DD 66 F5      [19] 2741 	ld	h,-11 (ix)
   1262 DD 7E FB      [19] 2742 	ld	a, -5 (ix)
   1265 77            [ 7] 2743 	ld	(hl), a
   1266 18 3B         [12] 2744 	jr	00105$
   1268                    2745 00104$:
                           2746 ;src/game.c:695: } else if (loc > g_enemies[i].max) {
   1268 DD 6E EB      [19] 2747 	ld	l,-21 (ix)
   126B DD 66 EC      [19] 2748 	ld	h,-20 (ix)
   126E 7E            [ 7] 2749 	ld	a, (hl)
   126F DD 77 FA      [19] 2750 	ld	-6 (ix), a
   1272 DD 77 F8      [19] 2751 	ld	-8 (ix), a
   1275 DD 36 F9 00   [19] 2752 	ld	-7 (ix), #0x00
   1279 DD 7E F8      [19] 2753 	ld	a, -8 (ix)
   127C DD 96 FC      [19] 2754 	sub	a, -4 (ix)
   127F DD 7E F9      [19] 2755 	ld	a, -7 (ix)
   1282 DD 9E FD      [19] 2756 	sbc	a, -3 (ix)
   1285 E2 8A 12      [10] 2757 	jp	PO, 00160$
   1288 EE 80         [ 7] 2758 	xor	a, #0x80
   128A                    2759 00160$:
   128A F2 A3 12      [10] 2760 	jp	P, 00105$
                           2761 ;src/game.c:696: loc = g_enemies[i].max;
   128D DD 7E F8      [19] 2762 	ld	a, -8 (ix)
   1290 DD 77 FC      [19] 2763 	ld	-4 (ix), a
   1293 DD 7E F9      [19] 2764 	ld	a, -7 (ix)
   1296 DD 77 FD      [19] 2765 	ld	-3 (ix), a
                           2766 ;src/game.c:697: g_enemies[i].dx = -g_enemies[i].dx;
   1299 DD 6E F4      [19] 2767 	ld	l,-12 (ix)
   129C DD 66 F5      [19] 2768 	ld	h,-11 (ix)
   129F DD 7E FB      [19] 2769 	ld	a, -5 (ix)
   12A2 77            [ 7] 2770 	ld	(hl), a
   12A3                    2771 00105$:
                           2772 ;src/game.c:699: g_enemies[i].prev = g_enemies[i].loc;
   12A3 DD 6E F2      [19] 2773 	ld	l,-14 (ix)
   12A6 DD 66 F3      [19] 2774 	ld	h,-13 (ix)
   12A9 4E            [ 7] 2775 	ld	c, (hl)
   12AA DD 6E EF      [19] 2776 	ld	l,-17 (ix)
   12AD DD 66 F0      [19] 2777 	ld	h,-16 (ix)
   12B0 71            [ 7] 2778 	ld	(hl), c
                           2779 ;src/game.c:700: g_enemies[i].loc = loc;
   12B1 DD 4E FC      [19] 2780 	ld	c, -4 (ix)
   12B4 DD 6E F2      [19] 2781 	ld	l,-14 (ix)
   12B7 DD 66 F3      [19] 2782 	ld	h,-13 (ix)
   12BA 71            [ 7] 2783 	ld	(hl), c
                           2784 ;src/game.c:701: result = true;
   12BB DD 36 E8 01   [19] 2785 	ld	-24 (ix), #0x01
   12BF C3 87 13      [10] 2786 	jp	00120$
   12C2                    2787 00112$:
                           2788 ;src/game.c:703: loc = g_enemies[i].loc + g_enemies[i].dy;
   12C2 DD 7E F6      [19] 2789 	ld	a, -10 (ix)
   12C5 C6 04         [ 7] 2790 	add	a, #0x04
   12C7 DD 77 F8      [19] 2791 	ld	-8 (ix), a
   12CA DD 7E F7      [19] 2792 	ld	a, -9 (ix)
   12CD CE 00         [ 7] 2793 	adc	a, #0x00
   12CF DD 77 F9      [19] 2794 	ld	-7 (ix), a
   12D2 DD 6E F8      [19] 2795 	ld	l,-8 (ix)
   12D5 DD 66 F9      [19] 2796 	ld	h,-7 (ix)
   12D8 7E            [ 7] 2797 	ld	a, (hl)
   12D9 DD 77 FA      [19] 2798 	ld	-6 (ix), a
   12DC DD 77 FC      [19] 2799 	ld	-4 (ix), a
   12DF DD 7E FA      [19] 2800 	ld	a, -6 (ix)
   12E2 17            [ 4] 2801 	rla
   12E3 9F            [ 4] 2802 	sbc	a, a
   12E4 DD 77 FD      [19] 2803 	ld	-3 (ix), a
   12E7 DD 7E FE      [19] 2804 	ld	a, -2 (ix)
   12EA DD 86 FC      [19] 2805 	add	a, -4 (ix)
   12ED DD 77 FC      [19] 2806 	ld	-4 (ix), a
   12F0 DD 7E FF      [19] 2807 	ld	a, -1 (ix)
   12F3 DD 8E FD      [19] 2808 	adc	a, -3 (ix)
   12F6 DD 77 FD      [19] 2809 	ld	-3 (ix), a
   12F9 DD 7E FC      [19] 2810 	ld	a, -4 (ix)
   12FC DD 77 E9      [19] 2811 	ld	-23 (ix), a
   12FF DD 7E FD      [19] 2812 	ld	a, -3 (ix)
   1302 DD 77 EA      [19] 2813 	ld	-22 (ix), a
                           2814 ;src/game.c:706: g_enemies[i].dy = -g_enemies[i].dy;
   1305 AF            [ 4] 2815 	xor	a, a
   1306 DD 96 FA      [19] 2816 	sub	a, -6 (ix)
   1309 4F            [ 4] 2817 	ld	c, a
                           2818 ;src/game.c:704: if (loc < g_enemies[i].min) {
   130A DD 7E E9      [19] 2819 	ld	a, -23 (ix)
   130D DD 96 ED      [19] 2820 	sub	a, -19 (ix)
   1310 DD 7E EA      [19] 2821 	ld	a, -22 (ix)
   1313 DD 9E EE      [19] 2822 	sbc	a, -18 (ix)
   1316 E2 1B 13      [10] 2823 	jp	PO, 00161$
   1319 EE 80         [ 7] 2824 	xor	a, #0x80
   131B                    2825 00161$:
   131B F2 33 13      [10] 2826 	jp	P, 00109$
                           2827 ;src/game.c:705: loc = g_enemies[i].min;
   131E DD 46 ED      [19] 2828 	ld	b, -19 (ix)
   1321 DD 5E EE      [19] 2829 	ld	e, -18 (ix)
   1324 DD 70 E9      [19] 2830 	ld	-23 (ix), b
   1327 DD 73 EA      [19] 2831 	ld	-22 (ix), e
                           2832 ;src/game.c:706: g_enemies[i].dy = -g_enemies[i].dy;
   132A DD 6E F8      [19] 2833 	ld	l,-8 (ix)
   132D DD 66 F9      [19] 2834 	ld	h,-7 (ix)
   1330 71            [ 7] 2835 	ld	(hl), c
   1331 18 26         [12] 2836 	jr	00110$
   1333                    2837 00109$:
                           2838 ;src/game.c:707: } else if (loc > g_enemies[i].max) {
   1333 DD 6E EB      [19] 2839 	ld	l,-21 (ix)
   1336 DD 66 EC      [19] 2840 	ld	h,-20 (ix)
   1339 5E            [ 7] 2841 	ld	e, (hl)
   133A 06 00         [ 7] 2842 	ld	b, #0x00
   133C 7B            [ 4] 2843 	ld	a, e
   133D DD 96 E9      [19] 2844 	sub	a, -23 (ix)
   1340 78            [ 4] 2845 	ld	a, b
   1341 DD 9E EA      [19] 2846 	sbc	a, -22 (ix)
   1344 E2 49 13      [10] 2847 	jp	PO, 00162$
   1347 EE 80         [ 7] 2848 	xor	a, #0x80
   1349                    2849 00162$:
   1349 F2 59 13      [10] 2850 	jp	P, 00110$
                           2851 ;src/game.c:708: loc = g_enemies[i].max;
   134C DD 73 E9      [19] 2852 	ld	-23 (ix), e
   134F DD 70 EA      [19] 2853 	ld	-22 (ix), b
                           2854 ;src/game.c:709: g_enemies[i].dy = -g_enemies[i].dy;
   1352 DD 6E F8      [19] 2855 	ld	l,-8 (ix)
   1355 DD 66 F9      [19] 2856 	ld	h,-7 (ix)
   1358 71            [ 7] 2857 	ld	(hl), c
   1359                    2858 00110$:
                           2859 ;src/game.c:711: g_enemies[i].prev = g_enemies[i].loc;
   1359 DD 6E F2      [19] 2860 	ld	l,-14 (ix)
   135C DD 66 F3      [19] 2861 	ld	h,-13 (ix)
   135F 4E            [ 7] 2862 	ld	c, (hl)
   1360 DD 6E EF      [19] 2863 	ld	l,-17 (ix)
   1363 DD 66 F0      [19] 2864 	ld	h,-16 (ix)
   1366 71            [ 7] 2865 	ld	(hl), c
                           2866 ;src/game.c:712: g_enemies[i].loc = loc;
   1367 DD 7E E9      [19] 2867 	ld	a, -23 (ix)
   136A DD 77 F8      [19] 2868 	ld	-8 (ix), a
   136D DD 6E F2      [19] 2869 	ld	l,-14 (ix)
   1370 DD 66 F3      [19] 2870 	ld	h,-13 (ix)
   1373 DD 7E F8      [19] 2871 	ld	a, -8 (ix)
   1376 77            [ 7] 2872 	ld	(hl), a
                           2873 ;src/game.c:713: result = true;
   1377 DD 36 E8 01   [19] 2874 	ld	-24 (ix), #0x01
   137B 18 0A         [12] 2875 	jr	00120$
   137D                    2876 00115$:
                           2877 ;src/game.c:718: g_enemies[i].prev = g_enemies[i].loc;
   137D DD 6E EF      [19] 2878 	ld	l,-17 (ix)
   1380 DD 66 F0      [19] 2879 	ld	h,-16 (ix)
   1383 DD 7E F1      [19] 2880 	ld	a, -15 (ix)
   1386 77            [ 7] 2881 	ld	(hl), a
   1387                    2882 00120$:
                           2883 ;src/game.c:685: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1387 DD 34 E7      [23] 2884 	inc	-25 (ix)
   138A C3 33 11      [10] 2885 	jp	00119$
   138D                    2886 00117$:
                           2887 ;src/game.c:722: return result;
   138D DD 6E E8      [19] 2888 	ld	l, -24 (ix)
   1390 DD F9         [10] 2889 	ld	sp, ix
   1392 DD E1         [14] 2890 	pop	ix
   1394 C9            [10] 2891 	ret
                           2892 ;src/game.c:726: static bool g_move_bolts(void) {
                           2893 ;	---------------------------------
                           2894 ; Function g_move_bolts
                           2895 ; ---------------------------------
   1395                    2896 _g_move_bolts:
   1395 DD E5         [15] 2897 	push	ix
   1397 DD 21 00 00   [14] 2898 	ld	ix,#0
   139B DD 39         [15] 2899 	add	ix,sp
   139D 21 E2 FF      [10] 2900 	ld	hl, #-30
   13A0 39            [11] 2901 	add	hl, sp
   13A1 F9            [ 6] 2902 	ld	sp, hl
                           2903 ;src/game.c:728: bool mv = false;
   13A2 DD 36 E3 00   [19] 2904 	ld	-29 (ix), #0x00
                           2905 ;src/game.c:733: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   13A6 DD 36 E2 00   [19] 2906 	ld	-30 (ix), #0x00
   13AA                    2907 00108$:
   13AA 3E 03         [ 7] 2908 	ld	a, #0x03
   13AC DD 96 E2      [19] 2909 	sub	a, -30 (ix)
   13AF E2 B4 13      [10] 2910 	jp	PO, 00134$
   13B2 EE 80         [ 7] 2911 	xor	a, #0x80
   13B4                    2912 00134$:
   13B4 FA 2F 17      [10] 2913 	jp	M, 00106$
                           2914 ;src/game.c:735: if (g_bolts[i].active) {
   13B7 DD 4E E2      [19] 2915 	ld	c, -30 (ix)
   13BA 79            [ 4] 2916 	ld	a, c
   13BB CB 07         [ 8] 2917 	rlc	a
   13BD 9F            [ 4] 2918 	sbc	a, a
   13BE 47            [ 4] 2919 	ld	b, a
   13BF 69            [ 4] 2920 	ld	l, c
   13C0 60            [ 4] 2921 	ld	h, b
   13C1 29            [11] 2922 	add	hl, hl
   13C2 09            [11] 2923 	add	hl, bc
   13C3 29            [11] 2924 	add	hl, hl
   13C4 09            [11] 2925 	add	hl, bc
   13C5 29            [11] 2926 	add	hl, hl
   13C6 DD 75 F5      [19] 2927 	ld	-11 (ix), l
   13C9 DD 74 F6      [19] 2928 	ld	-10 (ix), h
   13CC 3E 0B         [ 7] 2929 	ld	a, #<(_g_bolts)
   13CE DD 86 F5      [19] 2930 	add	a, -11 (ix)
   13D1 DD 77 F5      [19] 2931 	ld	-11 (ix), a
   13D4 3E 9E         [ 7] 2932 	ld	a, #>(_g_bolts)
   13D6 DD 8E F6      [19] 2933 	adc	a, -10 (ix)
   13D9 DD 77 F6      [19] 2934 	ld	-10 (ix), a
   13DC DD 7E F5      [19] 2935 	ld	a, -11 (ix)
   13DF C6 05         [ 7] 2936 	add	a, #0x05
   13E1 DD 77 F8      [19] 2937 	ld	-8 (ix), a
   13E4 DD 7E F6      [19] 2938 	ld	a, -10 (ix)
   13E7 CE 00         [ 7] 2939 	adc	a, #0x00
   13E9 DD 77 F9      [19] 2940 	ld	-7 (ix), a
   13EC DD 6E F8      [19] 2941 	ld	l,-8 (ix)
   13EF DD 66 F9      [19] 2942 	ld	h,-7 (ix)
   13F2 7E            [ 7] 2943 	ld	a, (hl)
   13F3 DD 77 F7      [19] 2944 	ld	-9 (ix), a
   13F6 DD CB F7 46   [20] 2945 	bit	0, -9 (ix)
   13FA CA 29 17      [10] 2946 	jp	Z, 00105$
                           2947 ;src/game.c:737: flag = i % 2 == 0 ? FLAG_V_BOLT : FLAG_H_BOLT;
   13FD 3E 02         [ 7] 2948 	ld	a, #0x02
   13FF F5            [11] 2949 	push	af
   1400 33            [ 6] 2950 	inc	sp
   1401 DD 7E E2      [19] 2951 	ld	a, -30 (ix)
   1404 F5            [11] 2952 	push	af
   1405 33            [ 6] 2953 	inc	sp
   1406 CD 31 8D      [17] 2954 	call	__moduschar
   1409 F1            [10] 2955 	pop	af
   140A 7D            [ 4] 2956 	ld	a, l
   140B B7            [ 4] 2957 	or	a, a
   140C 20 04         [12] 2958 	jr	NZ,00111$
   140E 0E 04         [ 7] 2959 	ld	c, #0x04
   1410 18 02         [12] 2960 	jr	00112$
   1412                    2961 00111$:
   1412 0E 08         [ 7] 2962 	ld	c, #0x08
   1414                    2963 00112$:
   1414 DD 71 EA      [19] 2964 	ld	-22 (ix), c
                           2965 ;src/game.c:739: tx = g_bolts[i].x + g_bolts[i].dx;
   1417 DD 7E F5      [19] 2966 	ld	a, -11 (ix)
   141A C6 01         [ 7] 2967 	add	a, #0x01
   141C DD 77 F1      [19] 2968 	ld	-15 (ix), a
   141F DD 7E F6      [19] 2969 	ld	a, -10 (ix)
   1422 CE 00         [ 7] 2970 	adc	a, #0x00
   1424 DD 77 F2      [19] 2971 	ld	-14 (ix), a
   1427 DD 6E F1      [19] 2972 	ld	l,-15 (ix)
   142A DD 66 F2      [19] 2973 	ld	h,-14 (ix)
   142D 4E            [ 7] 2974 	ld	c, (hl)
   142E DD 71 EF      [19] 2975 	ld	-17 (ix), c
   1431 DD 36 F0 00   [19] 2976 	ld	-16 (ix), #0x00
   1435 DD 7E F5      [19] 2977 	ld	a, -11 (ix)
   1438 DD 77 ED      [19] 2978 	ld	-19 (ix), a
   143B DD 7E F6      [19] 2979 	ld	a, -10 (ix)
   143E DD 77 EE      [19] 2980 	ld	-18 (ix), a
   1441 DD 6E ED      [19] 2981 	ld	l,-19 (ix)
   1444 DD 66 EE      [19] 2982 	ld	h,-18 (ix)
   1447 11 06 00      [10] 2983 	ld	de, #0x0006
   144A 19            [11] 2984 	add	hl, de
   144B 7E            [ 7] 2985 	ld	a, (hl)
   144C DD 77 ED      [19] 2986 	ld	-19 (ix), a
   144F DD 77 ED      [19] 2987 	ld	-19 (ix), a
   1452 17            [ 4] 2988 	rla
   1453 9F            [ 4] 2989 	sbc	a, a
   1454 DD 77 EE      [19] 2990 	ld	-18 (ix), a
   1457 DD 7E ED      [19] 2991 	ld	a, -19 (ix)
   145A DD 86 EF      [19] 2992 	add	a, -17 (ix)
   145D DD 77 E8      [19] 2993 	ld	-24 (ix), a
   1460 DD 7E EE      [19] 2994 	ld	a, -18 (ix)
   1463 DD 8E F0      [19] 2995 	adc	a, -16 (ix)
   1466 DD 77 E9      [19] 2996 	ld	-23 (ix), a
                           2997 ;src/game.c:740: ty = g_bolts[i].y + g_bolts[i].dy;
   1469 DD 7E F5      [19] 2998 	ld	a, -11 (ix)
   146C C6 02         [ 7] 2999 	add	a, #0x02
   146E DD 77 ED      [19] 3000 	ld	-19 (ix), a
   1471 DD 7E F6      [19] 3001 	ld	a, -10 (ix)
   1474 CE 00         [ 7] 3002 	adc	a, #0x00
   1476 DD 77 EE      [19] 3003 	ld	-18 (ix), a
   1479 DD 6E ED      [19] 3004 	ld	l,-19 (ix)
   147C DD 66 EE      [19] 3005 	ld	h,-18 (ix)
   147F 4E            [ 7] 3006 	ld	c, (hl)
   1480 06 00         [ 7] 3007 	ld	b, #0x00
   1482 DD 6E F5      [19] 3008 	ld	l,-11 (ix)
   1485 DD 66 F6      [19] 3009 	ld	h,-10 (ix)
   1488 11 07 00      [10] 3010 	ld	de, #0x0007
   148B 19            [11] 3011 	add	hl, de
   148C 6E            [ 7] 3012 	ld	l, (hl)
   148D 7D            [ 4] 3013 	ld	a, l
   148E 17            [ 4] 3014 	rla
   148F 9F            [ 4] 3015 	sbc	a, a
   1490 67            [ 4] 3016 	ld	h, a
   1491 09            [11] 3017 	add	hl, bc
                           3018 ;src/game.c:743: if (!u_bounds_check(tx, ty)) {
   1492 DD 75 E6      [19] 3019 	ld	-26 (ix), l
   1495 DD 74 E7      [19] 3020 	ld	-25 (ix), h
   1498 E5            [11] 3021 	push	hl
   1499 DD 6E E8      [19] 3022 	ld	l,-24 (ix)
   149C DD 66 E9      [19] 3023 	ld	h,-23 (ix)
   149F E5            [11] 3024 	push	hl
   14A0 CD D4 2E      [17] 3025 	call	_u_bounds_check
   14A3 F1            [10] 3026 	pop	af
   14A4 F1            [10] 3027 	pop	af
   14A5 4D            [ 4] 3028 	ld	c, l
                           3029 ;src/game.c:739: tx = g_bolts[i].x + g_bolts[i].dx;
   14A6 DD 6E F1      [19] 3030 	ld	l,-15 (ix)
   14A9 DD 66 F2      [19] 3031 	ld	h,-14 (ix)
   14AC 46            [ 7] 3032 	ld	b, (hl)
                           3033 ;src/game.c:740: ty = g_bolts[i].y + g_bolts[i].dy;
   14AD DD 6E ED      [19] 3034 	ld	l,-19 (ix)
   14B0 DD 66 EE      [19] 3035 	ld	h,-18 (ix)
   14B3 5E            [ 7] 3036 	ld	e, (hl)
                           3037 ;src/game.c:747: g_level[idx] &= ~flag;
   14B4 DD 7E EA      [19] 3038 	ld	a, -22 (ix)
   14B7 2F            [ 4] 3039 	cpl
   14B8 DD 77 EF      [19] 3040 	ld	-17 (ix), a
                           3041 ;src/game.c:749: g_bolts[i].dp = true;
   14BB DD 7E F5      [19] 3042 	ld	a, -11 (ix)
   14BE C6 08         [ 7] 3043 	add	a, #0x08
   14C0 DD 77 EB      [19] 3044 	ld	-21 (ix), a
   14C3 DD 7E F6      [19] 3045 	ld	a, -10 (ix)
   14C6 CE 00         [ 7] 3046 	adc	a, #0x00
   14C8 DD 77 EC      [19] 3047 	ld	-20 (ix), a
                           3048 ;src/game.c:750: g_bolts[i].dp_x = g_bolts[i].x;
   14CB DD 7E F5      [19] 3049 	ld	a, -11 (ix)
   14CE C6 09         [ 7] 3050 	add	a, #0x09
   14D0 DD 77 FE      [19] 3051 	ld	-2 (ix), a
   14D3 DD 7E F6      [19] 3052 	ld	a, -10 (ix)
   14D6 CE 00         [ 7] 3053 	adc	a, #0x00
   14D8 DD 77 FF      [19] 3054 	ld	-1 (ix), a
                           3055 ;src/game.c:751: g_bolts[i].dp_y = g_bolts[i].y;
   14DB DD 7E F5      [19] 3056 	ld	a, -11 (ix)
   14DE C6 0A         [ 7] 3057 	add	a, #0x0a
   14E0 DD 77 FC      [19] 3058 	ld	-4 (ix), a
   14E3 DD 7E F6      [19] 3059 	ld	a, -10 (ix)
   14E6 CE 00         [ 7] 3060 	adc	a, #0x00
   14E8 DD 77 FD      [19] 3061 	ld	-3 (ix), a
                           3062 ;src/game.c:746: idx = u_get_xy(g_bolts[i].x, g_bolts[i].y);
   14EB DD 73 FA      [19] 3063 	ld	-6 (ix), e
   14EE DD 36 FB 00   [19] 3064 	ld	-5 (ix), #0x00
   14F2 DD 70 F3      [19] 3065 	ld	-13 (ix), b
   14F5 DD 36 F4 00   [19] 3066 	ld	-12 (ix), #0x00
                           3067 ;src/game.c:743: if (!u_bounds_check(tx, ty)) {
   14F9 CB 41         [ 8] 3068 	bit	0, c
   14FB C2 D2 15      [10] 3069 	jp	NZ, 00102$
                           3070 ;src/game.c:746: idx = u_get_xy(g_bolts[i].x, g_bolts[i].y);
   14FE DD 6E FA      [19] 3071 	ld	l,-6 (ix)
   1501 DD 66 FB      [19] 3072 	ld	h,-5 (ix)
   1504 E5            [11] 3073 	push	hl
   1505 DD 6E F3      [19] 3074 	ld	l,-13 (ix)
   1508 DD 66 F4      [19] 3075 	ld	h,-12 (ix)
   150B E5            [11] 3076 	push	hl
   150C CD 51 2B      [17] 3077 	call	_u_get_xy
   150F F1            [10] 3078 	pop	af
   1510 F1            [10] 3079 	pop	af
                           3080 ;src/game.c:747: g_level[idx] &= ~flag;
   1511 11 43 9E      [10] 3081 	ld	de, #_g_level
   1514 19            [11] 3082 	add	hl, de
   1515 7E            [ 7] 3083 	ld	a, (hl)
   1516 DD A6 EF      [19] 3084 	and	a, -17 (ix)
   1519 77            [ 7] 3085 	ld	(hl), a
                           3086 ;src/game.c:749: g_bolts[i].dp = true;
   151A DD 6E EB      [19] 3087 	ld	l,-21 (ix)
   151D DD 66 EC      [19] 3088 	ld	h,-20 (ix)
   1520 36 01         [10] 3089 	ld	(hl), #0x01
                           3090 ;src/game.c:750: g_bolts[i].dp_x = g_bolts[i].x;
   1522 DD 6E F1      [19] 3091 	ld	l,-15 (ix)
   1525 DD 66 F2      [19] 3092 	ld	h,-14 (ix)
   1528 4E            [ 7] 3093 	ld	c, (hl)
   1529 DD 6E FE      [19] 3094 	ld	l,-2 (ix)
   152C DD 66 FF      [19] 3095 	ld	h,-1 (ix)
   152F 71            [ 7] 3096 	ld	(hl), c
                           3097 ;src/game.c:751: g_bolts[i].dp_y = g_bolts[i].y;
   1530 DD 6E ED      [19] 3098 	ld	l,-19 (ix)
   1533 DD 66 EE      [19] 3099 	ld	h,-18 (ix)
   1536 4E            [ 7] 3100 	ld	c, (hl)
   1537 DD 6E FC      [19] 3101 	ld	l,-4 (ix)
   153A DD 66 FD      [19] 3102 	ld	h,-3 (ix)
   153D 71            [ 7] 3103 	ld	(hl), c
                           3104 ;src/game.c:753: g_bolts[i].active = false;
   153E DD 6E F8      [19] 3105 	ld	l,-8 (ix)
   1541 DD 66 F9      [19] 3106 	ld	h,-7 (ix)
   1544 36 00         [10] 3107 	ld	(hl), #0x00
                           3108 ;src/game.c:754: g_bolts[i].px = g_bolts[i].x;
   1546 DD 7E F5      [19] 3109 	ld	a, -11 (ix)
   1549 C6 03         [ 7] 3110 	add	a, #0x03
   154B DD 77 F8      [19] 3111 	ld	-8 (ix), a
   154E DD 7E F6      [19] 3112 	ld	a, -10 (ix)
   1551 CE 00         [ 7] 3113 	adc	a, #0x00
   1553 DD 77 F9      [19] 3114 	ld	-7 (ix), a
   1556 DD 6E F1      [19] 3115 	ld	l,-15 (ix)
   1559 DD 66 F2      [19] 3116 	ld	h,-14 (ix)
   155C 4E            [ 7] 3117 	ld	c, (hl)
   155D DD 6E F8      [19] 3118 	ld	l,-8 (ix)
   1560 DD 66 F9      [19] 3119 	ld	h,-7 (ix)
   1563 71            [ 7] 3120 	ld	(hl), c
                           3121 ;src/game.c:755: g_bolts[i].py = g_bolts[i].y;
   1564 DD 7E F5      [19] 3122 	ld	a, -11 (ix)
   1567 C6 04         [ 7] 3123 	add	a, #0x04
   1569 DD 77 F8      [19] 3124 	ld	-8 (ix), a
   156C DD 7E F6      [19] 3125 	ld	a, -10 (ix)
   156F CE 00         [ 7] 3126 	adc	a, #0x00
   1571 DD 77 F9      [19] 3127 	ld	-7 (ix), a
   1574 DD 6E ED      [19] 3128 	ld	l,-19 (ix)
   1577 DD 66 EE      [19] 3129 	ld	h,-18 (ix)
   157A 4E            [ 7] 3130 	ld	c, (hl)
   157B DD 6E F8      [19] 3131 	ld	l,-8 (ix)
   157E DD 66 F9      [19] 3132 	ld	h,-7 (ix)
   1581 71            [ 7] 3133 	ld	(hl), c
                           3134 ;src/game.c:757: --g_bolt_count;
   1582 21 8E A2      [10] 3135 	ld	hl, #_g_bolt_count+0
   1585 35            [11] 3136 	dec	(hl)
                           3137 ;src/game.c:758: g_enemies[i].fired = false;
   1586 DD 7E E2      [19] 3138 	ld	a, -30 (ix)
   1589 DD 77 F8      [19] 3139 	ld	-8 (ix), a
   158C DD 7E E2      [19] 3140 	ld	a, -30 (ix)
   158F 17            [ 4] 3141 	rla
   1590 9F            [ 4] 3142 	sbc	a, a
   1591 DD 77 F9      [19] 3143 	ld	-7 (ix), a
   1594 3E 04         [ 7] 3144 	ld	a, #0x03+1
   1596 18 08         [12] 3145 	jr	00136$
   1598                    3146 00135$:
   1598 DD CB F8 26   [23] 3147 	sla	-8 (ix)
   159C DD CB F9 16   [23] 3148 	rl	-7 (ix)
   15A0                    3149 00136$:
   15A0 3D            [ 4] 3150 	dec	a
   15A1 20 F5         [12] 3151 	jr	NZ,00135$
   15A3 3E EB         [ 7] 3152 	ld	a, #<(_g_enemies)
   15A5 DD 86 F8      [19] 3153 	add	a, -8 (ix)
   15A8 DD 77 F8      [19] 3154 	ld	-8 (ix), a
   15AB 3E 9D         [ 7] 3155 	ld	a, #>(_g_enemies)
   15AD DD 8E F9      [19] 3156 	adc	a, -7 (ix)
   15B0 DD 77 F9      [19] 3157 	ld	-7 (ix), a
   15B3 DD 7E F8      [19] 3158 	ld	a, -8 (ix)
   15B6 C6 07         [ 7] 3159 	add	a, #0x07
   15B8 DD 77 F8      [19] 3160 	ld	-8 (ix), a
   15BB DD 7E F9      [19] 3161 	ld	a, -7 (ix)
   15BE CE 00         [ 7] 3162 	adc	a, #0x00
   15C0 DD 77 F9      [19] 3163 	ld	-7 (ix), a
   15C3 DD 6E F8      [19] 3164 	ld	l,-8 (ix)
   15C6 DD 66 F9      [19] 3165 	ld	h,-7 (ix)
   15C9 36 00         [10] 3166 	ld	(hl), #0x00
                           3167 ;src/game.c:760: mv = true;
   15CB DD 36 E3 01   [19] 3168 	ld	-29 (ix), #0x01
                           3169 ;src/game.c:761: continue;
   15CF C3 29 17      [10] 3170 	jp	00105$
   15D2                    3171 00102$:
                           3172 ;src/game.c:767: idx = u_get_xy(g_bolts[i].x, g_bolts[i].y);
   15D2 DD 6E FA      [19] 3173 	ld	l,-6 (ix)
   15D5 DD 66 FB      [19] 3174 	ld	h,-5 (ix)
   15D8 E5            [11] 3175 	push	hl
   15D9 DD 6E F3      [19] 3176 	ld	l,-13 (ix)
   15DC DD 66 F4      [19] 3177 	ld	h,-12 (ix)
   15DF E5            [11] 3178 	push	hl
   15E0 CD 51 2B      [17] 3179 	call	_u_get_xy
   15E3 F1            [10] 3180 	pop	af
   15E4 F1            [10] 3181 	pop	af
   15E5 DD 74 F4      [19] 3182 	ld	-12 (ix), h
   15E8 DD 75 F3      [19] 3183 	ld	-13 (ix), l
   15EB DD 75 E4      [19] 3184 	ld	-28 (ix), l
   15EE DD 7E F4      [19] 3185 	ld	a, -12 (ix)
   15F1 DD 77 E5      [19] 3186 	ld	-27 (ix), a
                           3187 ;src/game.c:768: g_level[idx] &= ~flag;
   15F4 3E 43         [ 7] 3188 	ld	a, #<(_g_level)
   15F6 DD 86 E4      [19] 3189 	add	a, -28 (ix)
   15F9 DD 77 F3      [19] 3190 	ld	-13 (ix), a
   15FC 3E 9E         [ 7] 3191 	ld	a, #>(_g_level)
   15FE DD 8E E5      [19] 3192 	adc	a, -27 (ix)
   1601 DD 77 F4      [19] 3193 	ld	-12 (ix), a
   1604 DD 6E F3      [19] 3194 	ld	l,-13 (ix)
   1607 DD 66 F4      [19] 3195 	ld	h,-12 (ix)
   160A 7E            [ 7] 3196 	ld	a, (hl)
   160B DD 77 FA      [19] 3197 	ld	-6 (ix), a
   160E DD A6 EF      [19] 3198 	and	a, -17 (ix)
   1611 DD 77 FA      [19] 3199 	ld	-6 (ix), a
   1614 DD 6E F3      [19] 3200 	ld	l,-13 (ix)
   1617 DD 66 F4      [19] 3201 	ld	h,-12 (ix)
   161A DD 7E FA      [19] 3202 	ld	a, -6 (ix)
   161D 77            [ 7] 3203 	ld	(hl), a
                           3204 ;src/game.c:770: g_bolts[i].dp = true;
   161E DD 6E EB      [19] 3205 	ld	l,-21 (ix)
   1621 DD 66 EC      [19] 3206 	ld	h,-20 (ix)
   1624 36 01         [10] 3207 	ld	(hl), #0x01
                           3208 ;src/game.c:771: g_bolts[i].dp_x = g_bolts[i].x;
   1626 DD 6E F1      [19] 3209 	ld	l,-15 (ix)
   1629 DD 66 F2      [19] 3210 	ld	h,-14 (ix)
   162C 7E            [ 7] 3211 	ld	a, (hl)
   162D DD 77 F3      [19] 3212 	ld	-13 (ix), a
   1630 DD 6E FE      [19] 3213 	ld	l,-2 (ix)
   1633 DD 66 FF      [19] 3214 	ld	h,-1 (ix)
   1636 DD 7E F3      [19] 3215 	ld	a, -13 (ix)
   1639 77            [ 7] 3216 	ld	(hl), a
                           3217 ;src/game.c:772: g_bolts[i].dp_y = g_bolts[i].y;
   163A DD 6E ED      [19] 3218 	ld	l,-19 (ix)
   163D DD 66 EE      [19] 3219 	ld	h,-18 (ix)
   1640 7E            [ 7] 3220 	ld	a, (hl)
   1641 DD 77 F3      [19] 3221 	ld	-13 (ix), a
   1644 DD 6E FC      [19] 3222 	ld	l,-4 (ix)
   1647 DD 66 FD      [19] 3223 	ld	h,-3 (ix)
   164A DD 7E F3      [19] 3224 	ld	a, -13 (ix)
   164D 77            [ 7] 3225 	ld	(hl), a
                           3226 ;src/game.c:775: g_bolts[i].x = tx;
   164E DD 7E E8      [19] 3227 	ld	a, -24 (ix)
   1651 DD 77 F3      [19] 3228 	ld	-13 (ix), a
   1654 DD 6E F1      [19] 3229 	ld	l,-15 (ix)
   1657 DD 66 F2      [19] 3230 	ld	h,-14 (ix)
   165A DD 7E F3      [19] 3231 	ld	a, -13 (ix)
   165D 77            [ 7] 3232 	ld	(hl), a
                           3233 ;src/game.c:776: g_bolts[i].y = ty;
   165E DD 7E E6      [19] 3234 	ld	a, -26 (ix)
   1661 DD 77 FA      [19] 3235 	ld	-6 (ix), a
   1664 DD 6E ED      [19] 3236 	ld	l,-19 (ix)
   1667 DD 66 EE      [19] 3237 	ld	h,-18 (ix)
   166A DD 7E FA      [19] 3238 	ld	a, -6 (ix)
   166D 77            [ 7] 3239 	ld	(hl), a
                           3240 ;src/game.c:779: idx = u_get_xy(g_bolts[i].x, g_bolts[i].y);
   166E DD 7E FA      [19] 3241 	ld	a, -6 (ix)
   1671 DD 77 FA      [19] 3242 	ld	-6 (ix), a
   1674 DD 36 FB 00   [19] 3243 	ld	-5 (ix), #0x00
   1678 DD 7E F3      [19] 3244 	ld	a, -13 (ix)
   167B DD 77 F3      [19] 3245 	ld	-13 (ix), a
   167E DD 36 F4 00   [19] 3246 	ld	-12 (ix), #0x00
   1682 DD 6E FA      [19] 3247 	ld	l,-6 (ix)
   1685 DD 66 FB      [19] 3248 	ld	h,-5 (ix)
   1688 E5            [11] 3249 	push	hl
   1689 DD 6E F3      [19] 3250 	ld	l,-13 (ix)
   168C DD 66 F4      [19] 3251 	ld	h,-12 (ix)
   168F E5            [11] 3252 	push	hl
   1690 CD 51 2B      [17] 3253 	call	_u_get_xy
   1693 F1            [10] 3254 	pop	af
   1694 F1            [10] 3255 	pop	af
   1695 DD 74 F4      [19] 3256 	ld	-12 (ix), h
   1698 DD 75 F3      [19] 3257 	ld	-13 (ix), l
                           3258 ;src/game.c:780: g_level[idx] |= flag;
   169B 3E 43         [ 7] 3259 	ld	a, #<(_g_level)
   169D DD 86 F3      [19] 3260 	add	a, -13 (ix)
   16A0 DD 77 F3      [19] 3261 	ld	-13 (ix), a
   16A3 3E 9E         [ 7] 3262 	ld	a, #>(_g_level)
   16A5 DD 8E F4      [19] 3263 	adc	a, -12 (ix)
   16A8 DD 77 F4      [19] 3264 	ld	-12 (ix), a
   16AB DD 6E F3      [19] 3265 	ld	l,-13 (ix)
   16AE DD 66 F4      [19] 3266 	ld	h,-12 (ix)
   16B1 7E            [ 7] 3267 	ld	a, (hl)
   16B2 DD 77 FA      [19] 3268 	ld	-6 (ix), a
   16B5 DD B6 EA      [19] 3269 	or	a, -22 (ix)
   16B8 DD 77 FA      [19] 3270 	ld	-6 (ix), a
   16BB DD 6E F3      [19] 3271 	ld	l,-13 (ix)
   16BE DD 66 F4      [19] 3272 	ld	h,-12 (ix)
   16C1 DD 7E FA      [19] 3273 	ld	a, -6 (ix)
   16C4 77            [ 7] 3274 	ld	(hl), a
                           3275 ;src/game.c:782: g_bolts[i].dc = true;
   16C5 DD 7E F5      [19] 3276 	ld	a, -11 (ix)
   16C8 C6 0B         [ 7] 3277 	add	a, #0x0b
   16CA DD 77 F3      [19] 3278 	ld	-13 (ix), a
   16CD DD 7E F6      [19] 3279 	ld	a, -10 (ix)
   16D0 CE 00         [ 7] 3280 	adc	a, #0x00
   16D2 DD 77 F4      [19] 3281 	ld	-12 (ix), a
   16D5 DD 6E F3      [19] 3282 	ld	l,-13 (ix)
   16D8 DD 66 F4      [19] 3283 	ld	h,-12 (ix)
   16DB 36 01         [10] 3284 	ld	(hl), #0x01
                           3285 ;src/game.c:783: g_bolts[i].dc_x = g_bolts[i].x;
   16DD DD 7E F5      [19] 3286 	ld	a, -11 (ix)
   16E0 C6 0C         [ 7] 3287 	add	a, #0x0c
   16E2 DD 77 F3      [19] 3288 	ld	-13 (ix), a
   16E5 DD 7E F6      [19] 3289 	ld	a, -10 (ix)
   16E8 CE 00         [ 7] 3290 	adc	a, #0x00
   16EA DD 77 F4      [19] 3291 	ld	-12 (ix), a
   16ED DD 6E F1      [19] 3292 	ld	l,-15 (ix)
   16F0 DD 66 F2      [19] 3293 	ld	h,-14 (ix)
   16F3 7E            [ 7] 3294 	ld	a, (hl)
   16F4 DD 77 FA      [19] 3295 	ld	-6 (ix), a
   16F7 DD 6E F3      [19] 3296 	ld	l,-13 (ix)
   16FA DD 66 F4      [19] 3297 	ld	h,-12 (ix)
   16FD DD 7E FA      [19] 3298 	ld	a, -6 (ix)
   1700 77            [ 7] 3299 	ld	(hl), a
                           3300 ;src/game.c:784: g_bolts[i].dc_y = g_bolts[i].y;
   1701 DD 7E F5      [19] 3301 	ld	a, -11 (ix)
   1704 C6 0D         [ 7] 3302 	add	a, #0x0d
   1706 DD 77 F3      [19] 3303 	ld	-13 (ix), a
   1709 DD 7E F6      [19] 3304 	ld	a, -10 (ix)
   170C CE 00         [ 7] 3305 	adc	a, #0x00
   170E DD 77 F4      [19] 3306 	ld	-12 (ix), a
   1711 DD 6E ED      [19] 3307 	ld	l,-19 (ix)
   1714 DD 66 EE      [19] 3308 	ld	h,-18 (ix)
   1717 7E            [ 7] 3309 	ld	a, (hl)
   1718 DD 77 FA      [19] 3310 	ld	-6 (ix), a
   171B DD 6E F3      [19] 3311 	ld	l,-13 (ix)
   171E DD 66 F4      [19] 3312 	ld	h,-12 (ix)
   1721 DD 7E FA      [19] 3313 	ld	a, -6 (ix)
   1724 77            [ 7] 3314 	ld	(hl), a
                           3315 ;src/game.c:786: mv = true;
   1725 DD 36 E3 01   [19] 3316 	ld	-29 (ix), #0x01
   1729                    3317 00105$:
                           3318 ;src/game.c:733: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1729 DD 34 E2      [23] 3319 	inc	-30 (ix)
   172C C3 AA 13      [10] 3320 	jp	00108$
   172F                    3321 00106$:
                           3322 ;src/game.c:790: return mv;
   172F DD 6E E3      [19] 3323 	ld	l, -29 (ix)
   1732 DD F9         [10] 3324 	ld	sp, ix
   1734 DD E1         [14] 3325 	pop	ix
   1736 C9            [10] 3326 	ret
                           3327 ;src/game.c:794: static void g_fire_bolt(const dir_t dir) {
                           3328 ;	---------------------------------
                           3329 ; Function g_fire_bolt
                           3330 ; ---------------------------------
   1737                    3331 _g_fire_bolt:
   1737 DD E5         [15] 3332 	push	ix
   1739 DD 21 00 00   [14] 3333 	ld	ix,#0
   173D DD 39         [15] 3334 	add	ix,sp
   173F 21 FA FF      [10] 3335 	ld	hl, #-6
   1742 39            [11] 3336 	add	hl, sp
   1743 F9            [ 6] 3337 	ld	sp, hl
                           3338 ;src/game.c:799: if (g_bolts[dir].active || g_bolt_count == 4)
   1744 01 0B 9E      [10] 3339 	ld	bc, #_g_bolts+0
   1747 DD 5E 04      [19] 3340 	ld	e, 4 (ix)
   174A 7B            [ 4] 3341 	ld	a, e
   174B CB 07         [ 8] 3342 	rlc	a
   174D 9F            [ 4] 3343 	sbc	a, a
   174E 57            [ 4] 3344 	ld	d, a
   174F 6B            [ 4] 3345 	ld	l, e
   1750 62            [ 4] 3346 	ld	h, d
   1751 29            [11] 3347 	add	hl, hl
   1752 19            [11] 3348 	add	hl, de
   1753 29            [11] 3349 	add	hl, hl
   1754 19            [11] 3350 	add	hl, de
   1755 29            [11] 3351 	add	hl, hl
   1756 09            [11] 3352 	add	hl,bc
   1757 4D            [ 4] 3353 	ld	c, l
   1758 44            [ 4] 3354 	ld	b, h
   1759 21 05 00      [10] 3355 	ld	hl, #0x0005
   175C 09            [11] 3356 	add	hl,bc
   175D E3            [19] 3357 	ex	(sp), hl
   175E E1            [10] 3358 	pop	hl
   175F E5            [11] 3359 	push	hl
   1760 CB 46         [12] 3360 	bit	0, (hl)
   1762 C2 BC 18      [10] 3361 	jp	NZ,00110$
   1765 3A 8E A2      [13] 3362 	ld	a,(#_g_bolt_count + 0)
   1768 D6 04         [ 7] 3363 	sub	a, #0x04
                           3364 ;src/game.c:800: return;
   176A CA BC 18      [10] 3365 	jp	Z,00110$
                           3366 ;src/game.c:804: g_bolts[dir].x = g_enemies[dir].loc;
   176D 21 01 00      [10] 3367 	ld	hl, #0x0001
   1770 09            [11] 3368 	add	hl,bc
   1771 DD 75 FE      [19] 3369 	ld	-2 (ix), l
   1774 DD 74 FF      [19] 3370 	ld	-1 (ix), h
   1777 DD 6E 04      [19] 3371 	ld	l, 4 (ix)
   177A DD 7E 04      [19] 3372 	ld	a, 4 (ix)
   177D 17            [ 4] 3373 	rla
   177E 9F            [ 4] 3374 	sbc	a, a
   177F 67            [ 4] 3375 	ld	h, a
                           3376 ;src/game.c:805: g_bolts[dir].y = 0;
   1780 79            [ 4] 3377 	ld	a, c
   1781 C6 02         [ 7] 3378 	add	a, #0x02
   1783 DD 77 FC      [19] 3379 	ld	-4 (ix), a
   1786 78            [ 4] 3380 	ld	a, b
   1787 CE 00         [ 7] 3381 	adc	a, #0x00
   1789 DD 77 FD      [19] 3382 	ld	-3 (ix), a
                           3383 ;src/game.c:804: g_bolts[dir].x = g_enemies[dir].loc;
   178C 29            [11] 3384 	add	hl, hl
   178D 29            [11] 3385 	add	hl, hl
   178E 29            [11] 3386 	add	hl, hl
   178F EB            [ 4] 3387 	ex	de,hl
                           3388 ;src/game.c:802: switch (dir) {
   1790 DD 7E 04      [19] 3389 	ld	a, 4 (ix)
   1793 B7            [ 4] 3390 	or	a, a
   1794 28 18         [12] 3391 	jr	Z,00104$
   1796 DD 7E 04      [19] 3392 	ld	a, 4 (ix)
   1799 3D            [ 4] 3393 	dec	a
   179A 28 77         [12] 3394 	jr	Z,00106$
   179C DD 7E 04      [19] 3395 	ld	a, 4 (ix)
   179F D6 02         [ 7] 3396 	sub	a, #0x02
   17A1 28 3E         [12] 3397 	jr	Z,00105$
   17A3 DD 7E 04      [19] 3398 	ld	a, 4 (ix)
   17A6 D6 03         [ 7] 3399 	sub	a, #0x03
   17A8 CA 45 18      [10] 3400 	jp	Z,00107$
   17AB C3 BC 18      [10] 3401 	jp	00110$
                           3402 ;src/game.c:803: case DIR_NORTH:
   17AE                    3403 00104$:
                           3404 ;src/game.c:804: g_bolts[dir].x = g_enemies[dir].loc;
   17AE 21 EC 9D      [10] 3405 	ld	hl,#_g_enemies+0+1
   17B1 19            [11] 3406 	add	hl,de
   17B2 5E            [ 7] 3407 	ld	e, (hl)
   17B3 DD 6E FE      [19] 3408 	ld	l,-2 (ix)
   17B6 DD 66 FF      [19] 3409 	ld	h,-1 (ix)
   17B9 73            [ 7] 3410 	ld	(hl), e
                           3411 ;src/game.c:805: g_bolts[dir].y = 0;
   17BA DD 6E FC      [19] 3412 	ld	l,-4 (ix)
   17BD DD 66 FD      [19] 3413 	ld	h,-3 (ix)
   17C0 36 00         [10] 3414 	ld	(hl), #0x00
                           3415 ;src/game.c:806: idx = u_get_xy(g_bolts[dir].x, g_bolts[dir].y);
   17C2 DD 6E FC      [19] 3416 	ld	l,-4 (ix)
   17C5 DD 66 FD      [19] 3417 	ld	h,-3 (ix)
   17C8 6E            [ 7] 3418 	ld	l, (hl)
   17C9 26 00         [ 7] 3419 	ld	h, #0x00
   17CB 16 00         [ 7] 3420 	ld	d, #0x00
   17CD C5            [11] 3421 	push	bc
   17CE E5            [11] 3422 	push	hl
   17CF D5            [11] 3423 	push	de
   17D0 CD 51 2B      [17] 3424 	call	_u_get_xy
   17D3 F1            [10] 3425 	pop	af
   17D4 F1            [10] 3426 	pop	af
   17D5 EB            [ 4] 3427 	ex	de,hl
   17D6 C1            [10] 3428 	pop	bc
                           3429 ;src/game.c:807: g_level[idx] |= FLAG_V_BOLT;
   17D7 21 43 9E      [10] 3430 	ld	hl, #_g_level+0
   17DA 19            [11] 3431 	add	hl, de
   17DB CB D6         [15] 3432 	set	2, (hl)
   17DD 7E            [ 7] 3433 	ld	a, (hl)
                           3434 ;src/game.c:808: break;
   17DE C3 75 18      [10] 3435 	jp	00109$
                           3436 ;src/game.c:809: case DIR_SOUTH:
   17E1                    3437 00105$:
                           3438 ;src/game.c:810: g_bolts[dir].x = g_enemies[dir].loc;
   17E1 21 EC 9D      [10] 3439 	ld	hl,#_g_enemies+0+1
   17E4 19            [11] 3440 	add	hl,de
   17E5 5E            [ 7] 3441 	ld	e, (hl)
   17E6 DD 6E FE      [19] 3442 	ld	l,-2 (ix)
   17E9 DD 66 FF      [19] 3443 	ld	h,-1 (ix)
   17EC 73            [ 7] 3444 	ld	(hl), e
                           3445 ;src/game.c:811: g_bolts[dir].y = GRID_U_H - 1;
   17ED DD 6E FC      [19] 3446 	ld	l,-4 (ix)
   17F0 DD 66 FD      [19] 3447 	ld	h,-3 (ix)
   17F3 36 10         [10] 3448 	ld	(hl), #0x10
                           3449 ;src/game.c:812: idx = u_get_xy(g_bolts[dir].x, g_bolts[dir].y);
   17F5 DD 6E FC      [19] 3450 	ld	l,-4 (ix)
   17F8 DD 66 FD      [19] 3451 	ld	h,-3 (ix)
   17FB 6E            [ 7] 3452 	ld	l, (hl)
   17FC 26 00         [ 7] 3453 	ld	h, #0x00
   17FE 16 00         [ 7] 3454 	ld	d, #0x00
   1800 C5            [11] 3455 	push	bc
   1801 E5            [11] 3456 	push	hl
   1802 D5            [11] 3457 	push	de
   1803 CD 51 2B      [17] 3458 	call	_u_get_xy
   1806 F1            [10] 3459 	pop	af
   1807 F1            [10] 3460 	pop	af
   1808 EB            [ 4] 3461 	ex	de,hl
   1809 C1            [10] 3462 	pop	bc
                           3463 ;src/game.c:813: g_level[idx] |= FLAG_V_BOLT;
   180A 21 43 9E      [10] 3464 	ld	hl, #_g_level+0
   180D 19            [11] 3465 	add	hl, de
   180E CB D6         [15] 3466 	set	2, (hl)
   1810 7E            [ 7] 3467 	ld	a, (hl)
                           3468 ;src/game.c:814: break;
   1811 18 62         [12] 3469 	jr	00109$
                           3470 ;src/game.c:815: case DIR_EAST:
   1813                    3471 00106$:
                           3472 ;src/game.c:816: g_bolts[dir].x = GRID_U_W - 1;
   1813 DD 6E FE      [19] 3473 	ld	l,-2 (ix)
   1816 DD 66 FF      [19] 3474 	ld	h,-1 (ix)
   1819 36 18         [10] 3475 	ld	(hl), #0x18
                           3476 ;src/game.c:817: g_bolts[dir].y = g_enemies[dir].loc;
   181B 21 EC 9D      [10] 3477 	ld	hl,#_g_enemies+0+1
   181E 19            [11] 3478 	add	hl,de
   181F 5E            [ 7] 3479 	ld	e, (hl)
   1820 DD 6E FC      [19] 3480 	ld	l,-4 (ix)
   1823 DD 66 FD      [19] 3481 	ld	h,-3 (ix)
   1826 73            [ 7] 3482 	ld	(hl), e
                           3483 ;src/game.c:818: idx = u_get_xy(g_bolts[dir].x, g_bolts[dir].y);
   1827 16 00         [ 7] 3484 	ld	d, #0x00
   1829 DD 6E FE      [19] 3485 	ld	l,-2 (ix)
   182C DD 66 FF      [19] 3486 	ld	h,-1 (ix)
   182F 6E            [ 7] 3487 	ld	l, (hl)
   1830 26 00         [ 7] 3488 	ld	h, #0x00
   1832 C5            [11] 3489 	push	bc
   1833 D5            [11] 3490 	push	de
   1834 E5            [11] 3491 	push	hl
   1835 CD 51 2B      [17] 3492 	call	_u_get_xy
   1838 F1            [10] 3493 	pop	af
   1839 F1            [10] 3494 	pop	af
   183A EB            [ 4] 3495 	ex	de,hl
   183B C1            [10] 3496 	pop	bc
                           3497 ;src/game.c:819: g_level[idx] |= FLAG_H_BOLT;
   183C 21 43 9E      [10] 3498 	ld	hl, #_g_level+0
   183F 19            [11] 3499 	add	hl, de
   1840 CB DE         [15] 3500 	set	3, (hl)
   1842 7E            [ 7] 3501 	ld	a, (hl)
                           3502 ;src/game.c:820: break;
   1843 18 30         [12] 3503 	jr	00109$
                           3504 ;src/game.c:821: case DIR_WEST:
   1845                    3505 00107$:
                           3506 ;src/game.c:822: g_bolts[dir].x = 0;
   1845 DD 6E FE      [19] 3507 	ld	l,-2 (ix)
   1848 DD 66 FF      [19] 3508 	ld	h,-1 (ix)
   184B 36 00         [10] 3509 	ld	(hl), #0x00
                           3510 ;src/game.c:823: g_bolts[dir].y = g_enemies[dir].loc;
   184D 21 EC 9D      [10] 3511 	ld	hl,#_g_enemies+0+1
   1850 19            [11] 3512 	add	hl,de
   1851 5E            [ 7] 3513 	ld	e, (hl)
   1852 DD 6E FC      [19] 3514 	ld	l,-4 (ix)
   1855 DD 66 FD      [19] 3515 	ld	h,-3 (ix)
   1858 73            [ 7] 3516 	ld	(hl), e
                           3517 ;src/game.c:824: idx = u_get_xy(g_bolts[dir].x, g_bolts[dir].y);
   1859 16 00         [ 7] 3518 	ld	d, #0x00
   185B DD 6E FE      [19] 3519 	ld	l,-2 (ix)
   185E DD 66 FF      [19] 3520 	ld	h,-1 (ix)
   1861 6E            [ 7] 3521 	ld	l, (hl)
   1862 26 00         [ 7] 3522 	ld	h, #0x00
   1864 C5            [11] 3523 	push	bc
   1865 D5            [11] 3524 	push	de
   1866 E5            [11] 3525 	push	hl
   1867 CD 51 2B      [17] 3526 	call	_u_get_xy
   186A F1            [10] 3527 	pop	af
   186B F1            [10] 3528 	pop	af
   186C EB            [ 4] 3529 	ex	de,hl
   186D C1            [10] 3530 	pop	bc
                           3531 ;src/game.c:825: g_level[idx] |= FLAG_H_BOLT;
   186E 21 43 9E      [10] 3532 	ld	hl, #_g_level+0
   1871 19            [11] 3533 	add	hl, de
   1872 CB DE         [15] 3534 	set	3, (hl)
                           3535 ;src/game.c:826: break;
                           3536 ;src/game.c:827: default:
                           3537 ;src/game.c:828: return;
                           3538 ;src/game.c:830: }
   1874 7E            [ 7] 3539 	ld	a, (hl)
   1875                    3540 00109$:
                           3541 ;src/game.c:833: g_bolts[dir].dp = false;
   1875 21 08 00      [10] 3542 	ld	hl, #0x0008
   1878 09            [11] 3543 	add	hl, bc
   1879 36 00         [10] 3544 	ld	(hl), #0x00
                           3545 ;src/game.c:834: g_bolts[dir].dc = true;
   187B 21 0B 00      [10] 3546 	ld	hl, #0x000b
   187E 09            [11] 3547 	add	hl, bc
   187F 36 01         [10] 3548 	ld	(hl), #0x01
                           3549 ;src/game.c:835: g_bolts[dir].dc_x = g_bolts[dir].x;
   1881 21 0C 00      [10] 3550 	ld	hl, #0x000c
   1884 09            [11] 3551 	add	hl,bc
   1885 EB            [ 4] 3552 	ex	de,hl
   1886 DD 6E FE      [19] 3553 	ld	l,-2 (ix)
   1889 DD 66 FF      [19] 3554 	ld	h,-1 (ix)
   188C 7E            [ 7] 3555 	ld	a, (hl)
   188D 12            [ 7] 3556 	ld	(de), a
                           3557 ;src/game.c:836: g_bolts[dir].dc_y = g_bolts[dir].y;
   188E 21 0D 00      [10] 3558 	ld	hl, #0x000d
   1891 09            [11] 3559 	add	hl,bc
   1892 EB            [ 4] 3560 	ex	de,hl
   1893 DD 6E FC      [19] 3561 	ld	l,-4 (ix)
   1896 DD 66 FD      [19] 3562 	ld	h,-3 (ix)
   1899 7E            [ 7] 3563 	ld	a, (hl)
   189A 12            [ 7] 3564 	ld	(de), a
                           3565 ;src/game.c:837: g_bolts[dir].px = g_bolts[dir].x;
   189B 59            [ 4] 3566 	ld	e, c
   189C 50            [ 4] 3567 	ld	d, b
   189D 13            [ 6] 3568 	inc	de
   189E 13            [ 6] 3569 	inc	de
   189F 13            [ 6] 3570 	inc	de
   18A0 DD 6E FE      [19] 3571 	ld	l,-2 (ix)
   18A3 DD 66 FF      [19] 3572 	ld	h,-1 (ix)
   18A6 7E            [ 7] 3573 	ld	a, (hl)
   18A7 12            [ 7] 3574 	ld	(de), a
                           3575 ;src/game.c:838: g_bolts[dir].py = g_bolts[dir].y;
   18A8 03            [ 6] 3576 	inc	bc
   18A9 03            [ 6] 3577 	inc	bc
   18AA 03            [ 6] 3578 	inc	bc
   18AB 03            [ 6] 3579 	inc	bc
   18AC DD 6E FC      [19] 3580 	ld	l,-4 (ix)
   18AF DD 66 FD      [19] 3581 	ld	h,-3 (ix)
   18B2 7E            [ 7] 3582 	ld	a, (hl)
   18B3 02            [ 7] 3583 	ld	(bc), a
                           3584 ;src/game.c:839: g_bolts[dir].active = true;
   18B4 E1            [10] 3585 	pop	hl
   18B5 E5            [11] 3586 	push	hl
   18B6 36 01         [10] 3587 	ld	(hl), #0x01
                           3588 ;src/game.c:840: ++g_bolt_count;
   18B8 21 8E A2      [10] 3589 	ld	hl, #_g_bolt_count+0
   18BB 34            [11] 3590 	inc	(hl)
   18BC                    3591 00110$:
   18BC DD F9         [10] 3592 	ld	sp, ix
   18BE DD E1         [14] 3593 	pop	ix
   18C0 C9            [10] 3594 	ret
                           3595 ;src/game.c:844: static bool g_eat_pod() {
                           3596 ;	---------------------------------
                           3597 ; Function g_eat_pod
                           3598 ; ---------------------------------
   18C1                    3599 _g_eat_pod:
                           3600 ;src/game.c:849: idx = u_get_xy(g_player.x, g_player.y);
   18C1 21 F1 9F      [10] 3601 	ld	hl, #_g_player + 1
   18C4 5E            [ 7] 3602 	ld	e, (hl)
   18C5 16 00         [ 7] 3603 	ld	d, #0x00
   18C7 21 F0 9F      [10] 3604 	ld	hl, #_g_player + 0
   18CA 4E            [ 7] 3605 	ld	c, (hl)
   18CB 06 00         [ 7] 3606 	ld	b, #0x00
   18CD D5            [11] 3607 	push	de
   18CE C5            [11] 3608 	push	bc
   18CF CD 51 2B      [17] 3609 	call	_u_get_xy
   18D2 F1            [10] 3610 	pop	af
   18D3 F1            [10] 3611 	pop	af
                           3612 ;src/game.c:851: if (g_level[idx] & FLAG_POD) {
   18D4 01 43 9E      [10] 3613 	ld	bc,#_g_level+0
   18D7 09            [11] 3614 	add	hl,bc
   18D8 4E            [ 7] 3615 	ld	c, (hl)
   18D9 CB 49         [ 8] 3616 	bit	1, c
   18DB 28 1A         [12] 3617 	jr	Z,00104$
                           3618 ;src/game.c:852: g_level[idx] &= ~FLAG_POD;
   18DD CB 89         [ 8] 3619 	res	1, c
   18DF 71            [ 7] 3620 	ld	(hl), c
                           3621 ;src/game.c:853: if (g_music_sfx)
   18E0 21 EA 9D      [10] 3622 	ld	hl,#_g_music_sfx+0
   18E3 CB 46         [12] 3623 	bit	0, (hl)
   18E5 28 0D         [12] 3624 	jr	Z,00102$
                           3625 ;src/game.c:854: PlaySFX(1, CHANNEL_A, MAX_VOL);
   18E7 21 00 00      [10] 3626 	ld	hl, #0x0000
   18EA E5            [11] 3627 	push	hl
   18EB 3E 01         [ 7] 3628 	ld	a, #0x01
   18ED F5            [11] 3629 	push	af
   18EE 33            [ 6] 3630 	inc	sp
   18EF CD EF 68      [17] 3631 	call	_PlaySFX
   18F2 F1            [10] 3632 	pop	af
   18F3 33            [ 6] 3633 	inc	sp
   18F4                    3634 00102$:
                           3635 ;src/game.c:855: return true;
   18F4 2E 01         [ 7] 3636 	ld	l, #0x01
   18F6 C9            [10] 3637 	ret
   18F7                    3638 00104$:
                           3639 ;src/game.c:857: return false;
   18F7 2E 00         [ 7] 3640 	ld	l, #0x00
   18F9 C9            [10] 3641 	ret
                           3642 ;src/game.c:861: void g_interrupt(void) {
                           3643 ;	---------------------------------
                           3644 ; Function g_interrupt
                           3645 ; ---------------------------------
   18FA                    3646 _g_interrupt:
                           3647 ;src/game.c:863: if (g_int_idx == 0)
   18FA 3A 8C A2      [13] 3648 	ld	a,(#_g_int_idx + 0)
   18FD B7            [ 4] 3649 	or	a, a
   18FE 20 18         [12] 3650 	jr	NZ,00102$
                           3651 ;src/game.c:864: g_frame_c = ++g_frame_c % FC_MAX;
   1900 21 8D A2      [10] 3652 	ld	hl, #_g_frame_c+0
   1903 34            [11] 3653 	inc	(hl)
   1904 3E 32         [ 7] 3654 	ld	a, #0x32
   1906 F5            [11] 3655 	push	af
   1907 33            [ 6] 3656 	inc	sp
   1908 3A 8D A2      [13] 3657 	ld	a, (_g_frame_c)
   190B F5            [11] 3658 	push	af
   190C 33            [ 6] 3659 	inc	sp
   190D CD 3C 8E      [17] 3660 	call	__moduchar
   1910 F1            [10] 3661 	pop	af
   1911 FD 21 8D A2   [14] 3662 	ld	iy, #_g_frame_c
   1915 FD 75 00      [19] 3663 	ld	0 (iy), l
   1918                    3664 00102$:
                           3665 ;src/game.c:866: if (g_int_idx == 1)
   1918 3A 8C A2      [13] 3666 	ld	a,(#_g_int_idx + 0)
   191B 3D            [ 4] 3667 	dec	a
   191C 20 03         [12] 3668 	jr	NZ,00104$
                           3669 ;src/game.c:867: cpct_scanKeyboard_if();
   191E CD 6D 90      [17] 3670 	call	_cpct_scanKeyboard_if
   1921                    3671 00104$:
                           3672 ;src/game.c:870: if (g_music_sfx)
   1921 21 EA 9D      [10] 3673 	ld	hl,#_g_music_sfx+0
   1924 CB 46         [12] 3674 	bit	0, (hl)
   1926 28 0A         [12] 3675 	jr	Z,00108$
                           3676 ;src/game.c:871: if (g_int_idx == 3)
   1928 3A 8C A2      [13] 3677 	ld	a,(#_g_int_idx + 0)
   192B D6 03         [ 7] 3678 	sub	a, #0x03
   192D 20 03         [12] 3679 	jr	NZ,00108$
                           3680 ;src/game.c:872: PlaySound();
   192F CD 13 69      [17] 3681 	call	_PlaySound
   1932                    3682 00108$:
                           3683 ;src/game.c:874: g_int_idx = ++g_int_idx % 6;
   1932 21 8C A2      [10] 3684 	ld	hl, #_g_int_idx+0
   1935 34            [11] 3685 	inc	(hl)
   1936 3E 06         [ 7] 3686 	ld	a, #0x06
   1938 F5            [11] 3687 	push	af
   1939 33            [ 6] 3688 	inc	sp
   193A 3A 8C A2      [13] 3689 	ld	a, (_g_int_idx)
   193D F5            [11] 3690 	push	af
   193E 33            [ 6] 3691 	inc	sp
   193F CD 3C 8E      [17] 3692 	call	__moduchar
   1942 F1            [10] 3693 	pop	af
   1943 FD 21 8C A2   [14] 3694 	ld	iy, #_g_int_idx
   1947 FD 75 00      [19] 3695 	ld	0 (iy), l
                           3696 ;src/game.c:877: u_clock_interrupt();
   194A C3 2D 2F      [10] 3697 	jp  _u_clock_interrupt
                           3698 ;src/game.c:881: void g_reset_timers(void) {
                           3699 ;	---------------------------------
                           3700 ; Function g_reset_timers
                           3701 ; ---------------------------------
   194D                    3702 _g_reset_timers:
                           3703 ;src/game.c:883: g_int_idx = 0;
   194D 21 8C A2      [10] 3704 	ld	hl,#_g_int_idx + 0
   1950 36 00         [10] 3705 	ld	(hl), #0x00
                           3706 ;src/game.c:884: g_frame_c = 0;
   1952 21 8D A2      [10] 3707 	ld	hl,#_g_frame_c + 0
   1955 36 00         [10] 3708 	ld	(hl), #0x00
   1957 C9            [10] 3709 	ret
                           3710 ;src/game.c:888: static void g_draw_pause(void) {
                           3711 ;	---------------------------------
                           3712 ; Function g_draw_pause
                           3713 ; ---------------------------------
   1958                    3714 _g_draw_pause:
                           3715 ;src/game.c:890: const u8 pw = pa_sz.w * GRID_P_W, ph = pa_sz.h * GRID_P_H;
   1958 3A 48 03      [13] 3716 	ld	a, (#_pa_sz + 1)
   195B 4F            [ 4] 3717 	ld	c, a
   195C 87            [ 4] 3718 	add	a, a
   195D 87            [ 4] 3719 	add	a, a
   195E 81            [ 4] 3720 	add	a, c
   195F 87            [ 4] 3721 	add	a, a
                           3722 ;src/game.c:896: y = 200 - (ph + (2 * GRID_P_H));
   1960 C6 14         [ 7] 3723 	add	a, #0x14
   1962 4F            [ 4] 3724 	ld	c, a
   1963 3E C8         [ 7] 3725 	ld	a, #0xc8
   1965 91            [ 4] 3726 	sub	a, c
   1966 4F            [ 4] 3727 	ld	c, a
                           3728 ;src/game.c:898: y = y / 2;
   1967 CB 39         [ 8] 3729 	srl	c
                           3730 ;src/game.c:900: v_draw_box(&pa_sz);
   1969 C5            [11] 3731 	push	bc
   196A 21 47 03      [10] 3732 	ld	hl, #_pa_sz
   196D E5            [11] 3733 	push	hl
   196E CD 4C 3B      [17] 3734 	call	_v_draw_box
   1971 F1            [10] 3735 	pop	af
   1972 C1            [10] 3736 	pop	bc
                           3737 ;src/game.c:903: ty = y + LINE_P_H * 3;
   1973 79            [ 4] 3738 	ld	a, c
   1974 C6 12         [ 7] 3739 	add	a, #0x12
   1976 47            [ 4] 3740 	ld	b, a
                           3741 ;src/game.c:904: v_print_c(g_strings[94], ty, FONT_RED);
   1977 ED 5B 0E 6A   [20] 3742 	ld	de, (#_g_strings + 188)
   197B C5            [11] 3743 	push	bc
   197C AF            [ 4] 3744 	xor	a, a
   197D F5            [11] 3745 	push	af
   197E 33            [ 6] 3746 	inc	sp
   197F C5            [11] 3747 	push	bc
   1980 33            [ 6] 3748 	inc	sp
   1981 D5            [11] 3749 	push	de
   1982 CD DC 32      [17] 3750 	call	_v_print_c
   1985 F1            [10] 3751 	pop	af
   1986 F1            [10] 3752 	pop	af
   1987 C1            [10] 3753 	pop	bc
                           3754 ;src/game.c:905: ty = ty + LINE_P_H * 3;
   1988 78            [ 4] 3755 	ld	a, b
   1989 C6 12         [ 7] 3756 	add	a, #0x12
   198B 57            [ 4] 3757 	ld	d, a
                           3758 ;src/game.c:906: v_print_c(g_strings[95], ty, FONT_RED);
   198C ED 4B 10 6A   [20] 3759 	ld	bc, (#_g_strings + 190)
   1990 AF            [ 4] 3760 	xor	a, a
   1991 F5            [11] 3761 	push	af
   1992 33            [ 6] 3762 	inc	sp
   1993 D5            [11] 3763 	push	de
   1994 33            [ 6] 3764 	inc	sp
   1995 C5            [11] 3765 	push	bc
   1996 CD DC 32      [17] 3766 	call	_v_print_c
   1999 F1            [10] 3767 	pop	af
   199A F1            [10] 3768 	pop	af
   199B C9            [10] 3769 	ret
                           3770 ;src/game.c:910: static void g_draw_stage_clear(void) {
                           3771 ;	---------------------------------
                           3772 ; Function g_draw_stage_clear
                           3773 ; ---------------------------------
   199C                    3774 _g_draw_stage_clear:
   199C DD E5         [15] 3775 	push	ix
   199E DD 21 00 00   [14] 3776 	ld	ix,#0
   19A2 DD 39         [15] 3777 	add	ix,sp
   19A4 21 F8 FF      [10] 3778 	ld	hl, #-8
   19A7 39            [11] 3779 	add	hl, sp
   19A8 F9            [ 6] 3780 	ld	sp, hl
                           3781 ;src/game.c:912: const u8 pw = sc_sz.w * GRID_P_W, ph = sc_sz.h * GRID_P_H;
   19A9 3A 46 03      [13] 3782 	ld	a, (#_sc_sz + 1)
   19AC 4F            [ 4] 3783 	ld	c, a
   19AD 87            [ 4] 3784 	add	a, a
   19AE 87            [ 4] 3785 	add	a, a
   19AF 81            [ 4] 3786 	add	a, c
   19B0 87            [ 4] 3787 	add	a, a
                           3788 ;src/game.c:918: y = 200 - (ph + (2 * GRID_P_H));
   19B1 C6 14         [ 7] 3789 	add	a, #0x14
   19B3 4F            [ 4] 3790 	ld	c, a
   19B4 3E C8         [ 7] 3791 	ld	a, #0xc8
   19B6 91            [ 4] 3792 	sub	a, c
   19B7 4F            [ 4] 3793 	ld	c, a
                           3794 ;src/game.c:920: y = y / 2;
   19B8 CB 39         [ 8] 3795 	srl	c
                           3796 ;src/game.c:922: v_draw_box(&sc_sz);
   19BA C5            [11] 3797 	push	bc
   19BB 21 45 03      [10] 3798 	ld	hl, #_sc_sz
   19BE E5            [11] 3799 	push	hl
   19BF CD 4C 3B      [17] 3800 	call	_v_draw_box
   19C2 F1            [10] 3801 	pop	af
   19C3 C1            [10] 3802 	pop	bc
                           3803 ;src/game.c:925: ty = y + LINE_P_H * 3;
   19C4 79            [ 4] 3804 	ld	a, c
   19C5 C6 12         [ 7] 3805 	add	a, #0x12
   19C7 47            [ 4] 3806 	ld	b, a
                           3807 ;src/game.c:926: v_print_c(g_strings[90], ty, FONT_RED);
   19C8 ED 5B 06 6A   [20] 3808 	ld	de, (#_g_strings + 180)
   19CC C5            [11] 3809 	push	bc
   19CD AF            [ 4] 3810 	xor	a, a
   19CE F5            [11] 3811 	push	af
   19CF 33            [ 6] 3812 	inc	sp
   19D0 C5            [11] 3813 	push	bc
   19D1 33            [ 6] 3814 	inc	sp
   19D2 D5            [11] 3815 	push	de
   19D3 CD DC 32      [17] 3816 	call	_v_print_c
   19D6 F1            [10] 3817 	pop	af
   19D7 F1            [10] 3818 	pop	af
   19D8 C1            [10] 3819 	pop	bc
                           3820 ;src/game.c:927: ty += (LINE_P_H * 4);
   19D9 78            [ 4] 3821 	ld	a, b
   19DA C6 18         [ 7] 3822 	add	a, #0x18
   19DC 47            [ 4] 3823 	ld	b, a
                           3824 ;src/game.c:930: v_print_c(g_strings[91], ty, FONT_RED);
   19DD ED 5B 08 6A   [20] 3825 	ld	de, (#_g_strings + 182)
   19E1 C5            [11] 3826 	push	bc
   19E2 AF            [ 4] 3827 	xor	a, a
   19E3 F5            [11] 3828 	push	af
   19E4 33            [ 6] 3829 	inc	sp
   19E5 C5            [11] 3830 	push	bc
   19E6 33            [ 6] 3831 	inc	sp
   19E7 D5            [11] 3832 	push	de
   19E8 CD DC 32      [17] 3833 	call	_v_print_c
   19EB F1            [10] 3834 	pop	af
   19EC F1            [10] 3835 	pop	af
   19ED C1            [10] 3836 	pop	bc
                           3837 ;src/game.c:931: ty += LINE_P_H + 2;
   19EE 78            [ 4] 3838 	ld	a, b
   19EF C6 08         [ 7] 3839 	add	a, #0x08
   19F1 47            [ 4] 3840 	ld	b, a
                           3841 ;src/game.c:932: v_print(g_strings[80], l, ty, FONT_BLUE);
   19F2 ED 5B F2 69   [20] 3842 	ld	de, (#(_g_strings + 0x00a0) + 0)
   19F6 C5            [11] 3843 	push	bc
   19F7 3E 01         [ 7] 3844 	ld	a, #0x01
   19F9 F5            [11] 3845 	push	af
   19FA 33            [ 6] 3846 	inc	sp
   19FB C5            [11] 3847 	push	bc
   19FC 33            [ 6] 3848 	inc	sp
   19FD 3E 1E         [ 7] 3849 	ld	a, #0x1e
   19FF F5            [11] 3850 	push	af
   1A00 33            [ 6] 3851 	inc	sp
   1A01 D5            [11] 3852 	push	de
   1A02 CD 68 33      [17] 3853 	call	_v_print
   1A05 F1            [10] 3854 	pop	af
   1A06 F1            [10] 3855 	pop	af
   1A07 33            [ 6] 3856 	inc	sp
   1A08 2A 68 A0      [16] 3857 	ld	hl, (_g_current_score + 2)
   1A0B E5            [11] 3858 	push	hl
   1A0C 2A 66 A0      [16] 3859 	ld	hl, (_g_current_score)
   1A0F E5            [11] 3860 	push	hl
   1A10 CD F5 2A      [17] 3861 	call	_u_get_width
   1A13 F1            [10] 3862 	pop	af
   1A14 F1            [10] 3863 	pop	af
   1A15 C1            [10] 3864 	pop	bc
                           3865 ;src/game.c:934: v_print_n(g_current_score, l + (20 - (width * 2)), ty, FONT_BLUE);
   1A16 CB 25         [ 8] 3866 	sla	l
   1A18 3E 14         [ 7] 3867 	ld	a, #0x14
   1A1A 95            [ 4] 3868 	sub	a, l
   1A1B 4F            [ 4] 3869 	ld	c,a
   1A1C C6 1E         [ 7] 3870 	add	a, #0x1e
   1A1E 57            [ 4] 3871 	ld	d, a
   1A1F FD 21 66 A0   [14] 3872 	ld	iy, #_g_current_score
   1A23 FD 7E 00      [19] 3873 	ld	a, 0 (iy)
   1A26 DD 77 F8      [19] 3874 	ld	-8 (ix), a
   1A29 FD 7E 01      [19] 3875 	ld	a, 1 (iy)
   1A2C DD 77 F9      [19] 3876 	ld	-7 (ix), a
   1A2F FD 7E 02      [19] 3877 	ld	a, 2 (iy)
   1A32 DD 77 FA      [19] 3878 	ld	-6 (ix), a
   1A35 FD 7E 03      [19] 3879 	ld	a, 3 (iy)
   1A38 DD 77 FB      [19] 3880 	ld	-5 (ix), a
   1A3B DD 36 FC 00   [19] 3881 	ld	-4 (ix), #0x00
   1A3F DD 36 FD 00   [19] 3882 	ld	-3 (ix), #0x00
   1A43 DD 36 FE 00   [19] 3883 	ld	-2 (ix), #0x00
   1A47 DD 36 FF 00   [19] 3884 	ld	-1 (ix), #0x00
   1A4B C5            [11] 3885 	push	bc
   1A4C 3E 01         [ 7] 3886 	ld	a, #0x01
   1A4E F5            [11] 3887 	push	af
   1A4F 33            [ 6] 3888 	inc	sp
   1A50 4A            [ 4] 3889 	ld	c, d
   1A51 C5            [11] 3890 	push	bc
   1A52 DD 66 FF      [19] 3891 	ld	h, -1 (ix)
   1A55 DD 6E FE      [19] 3892 	ld	l, -2 (ix)
   1A58 E5            [11] 3893 	push	hl
   1A59 DD 66 FD      [19] 3894 	ld	h, -3 (ix)
   1A5C DD 6E FC      [19] 3895 	ld	l, -4 (ix)
   1A5F E5            [11] 3896 	push	hl
   1A60 DD 66 FB      [19] 3897 	ld	h, -5 (ix)
   1A63 DD 6E FA      [19] 3898 	ld	l, -6 (ix)
   1A66 E5            [11] 3899 	push	hl
   1A67 DD 66 F9      [19] 3900 	ld	h, -7 (ix)
   1A6A DD 6E F8      [19] 3901 	ld	l, -8 (ix)
   1A6D E5            [11] 3902 	push	hl
   1A6E CD 0E 33      [17] 3903 	call	_v_print_n
   1A71 21 0B 00      [10] 3904 	ld	hl, #11
   1A74 39            [11] 3905 	add	hl, sp
   1A75 F9            [ 6] 3906 	ld	sp, hl
   1A76 C1            [10] 3907 	pop	bc
                           3908 ;src/game.c:937: ty += (LINE_P_H * 2);
   1A77 78            [ 4] 3909 	ld	a, b
   1A78 C6 0C         [ 7] 3910 	add	a, #0x0c
   1A7A 47            [ 4] 3911 	ld	b, a
                           3912 ;src/game.c:938: v_print_c(g_strings[92], ty, FONT_RED);
   1A7B ED 5B 0A 6A   [20] 3913 	ld	de, (#_g_strings + 184)
   1A7F C5            [11] 3914 	push	bc
   1A80 AF            [ 4] 3915 	xor	a, a
   1A81 F5            [11] 3916 	push	af
   1A82 33            [ 6] 3917 	inc	sp
   1A83 C5            [11] 3918 	push	bc
   1A84 33            [ 6] 3919 	inc	sp
   1A85 D5            [11] 3920 	push	de
   1A86 CD DC 32      [17] 3921 	call	_v_print_c
   1A89 F1            [10] 3922 	pop	af
   1A8A F1            [10] 3923 	pop	af
   1A8B C1            [10] 3924 	pop	bc
                           3925 ;src/game.c:939: ty += LINE_P_H + 2;
   1A8C 78            [ 4] 3926 	ld	a, b
   1A8D C6 08         [ 7] 3927 	add	a, #0x08
   1A8F 47            [ 4] 3928 	ld	b, a
                           3929 ;src/game.c:940: v_print(g_strings[80], l, ty, FONT_BLUE);
   1A90 ED 5B F2 69   [20] 3930 	ld	de, (#(_g_strings + 0x00a0) + 0)
   1A94 C5            [11] 3931 	push	bc
   1A95 3E 01         [ 7] 3932 	ld	a, #0x01
   1A97 F5            [11] 3933 	push	af
   1A98 33            [ 6] 3934 	inc	sp
   1A99 C5            [11] 3935 	push	bc
   1A9A 33            [ 6] 3936 	inc	sp
   1A9B 3E 1E         [ 7] 3937 	ld	a, #0x1e
   1A9D F5            [11] 3938 	push	af
   1A9E 33            [ 6] 3939 	inc	sp
   1A9F D5            [11] 3940 	push	de
   1AA0 CD 68 33      [17] 3941 	call	_v_print
   1AA3 F1            [10] 3942 	pop	af
   1AA4 F1            [10] 3943 	pop	af
   1AA5 33            [ 6] 3944 	inc	sp
   1AA6 2A 6C A0      [16] 3945 	ld	hl, (_b_score + 2)
   1AA9 E5            [11] 3946 	push	hl
   1AAA 2A 6A A0      [16] 3947 	ld	hl, (_b_score)
   1AAD E5            [11] 3948 	push	hl
   1AAE CD F5 2A      [17] 3949 	call	_u_get_width
   1AB1 F1            [10] 3950 	pop	af
   1AB2 F1            [10] 3951 	pop	af
   1AB3 C1            [10] 3952 	pop	bc
                           3953 ;src/game.c:942: v_print_n(b_score, l + (20 - (width * 2)), ty, FONT_BLUE);
   1AB4 CB 25         [ 8] 3954 	sla	l
   1AB6 3E 14         [ 7] 3955 	ld	a, #0x14
   1AB8 95            [ 4] 3956 	sub	a, l
   1AB9 4F            [ 4] 3957 	ld	c,a
   1ABA C6 1E         [ 7] 3958 	add	a, #0x1e
   1ABC 57            [ 4] 3959 	ld	d, a
   1ABD FD 21 6A A0   [14] 3960 	ld	iy, #_b_score
   1AC1 FD 7E 00      [19] 3961 	ld	a, 0 (iy)
   1AC4 DD 77 F8      [19] 3962 	ld	-8 (ix), a
   1AC7 FD 7E 01      [19] 3963 	ld	a, 1 (iy)
   1ACA DD 77 F9      [19] 3964 	ld	-7 (ix), a
   1ACD FD 7E 02      [19] 3965 	ld	a, 2 (iy)
   1AD0 DD 77 FA      [19] 3966 	ld	-6 (ix), a
   1AD3 FD 7E 03      [19] 3967 	ld	a, 3 (iy)
   1AD6 DD 77 FB      [19] 3968 	ld	-5 (ix), a
   1AD9 DD 36 FC 00   [19] 3969 	ld	-4 (ix), #0x00
   1ADD DD 36 FD 00   [19] 3970 	ld	-3 (ix), #0x00
   1AE1 DD 36 FE 00   [19] 3971 	ld	-2 (ix), #0x00
   1AE5 DD 36 FF 00   [19] 3972 	ld	-1 (ix), #0x00
   1AE9 C5            [11] 3973 	push	bc
   1AEA 3E 01         [ 7] 3974 	ld	a, #0x01
   1AEC F5            [11] 3975 	push	af
   1AED 33            [ 6] 3976 	inc	sp
   1AEE 4A            [ 4] 3977 	ld	c, d
   1AEF C5            [11] 3978 	push	bc
   1AF0 DD 66 FF      [19] 3979 	ld	h, -1 (ix)
   1AF3 DD 6E FE      [19] 3980 	ld	l, -2 (ix)
   1AF6 E5            [11] 3981 	push	hl
   1AF7 DD 66 FD      [19] 3982 	ld	h, -3 (ix)
   1AFA DD 6E FC      [19] 3983 	ld	l, -4 (ix)
   1AFD E5            [11] 3984 	push	hl
   1AFE DD 66 FB      [19] 3985 	ld	h, -5 (ix)
   1B01 DD 6E FA      [19] 3986 	ld	l, -6 (ix)
   1B04 E5            [11] 3987 	push	hl
   1B05 DD 66 F9      [19] 3988 	ld	h, -7 (ix)
   1B08 DD 6E F8      [19] 3989 	ld	l, -8 (ix)
   1B0B E5            [11] 3990 	push	hl
   1B0C CD 0E 33      [17] 3991 	call	_v_print_n
   1B0F 21 0B 00      [10] 3992 	ld	hl, #11
   1B12 39            [11] 3993 	add	hl, sp
   1B13 F9            [ 6] 3994 	ld	sp, hl
   1B14 C1            [10] 3995 	pop	bc
                           3996 ;src/game.c:945: g_current_score += b_score;
   1B15 21 6A A0      [10] 3997 	ld	hl, #_b_score
   1B18 D5            [11] 3998 	push	de
   1B19 FD 21 66 A0   [14] 3999 	ld	iy, #_g_current_score
   1B1D FD E5         [15] 4000 	push	iy
   1B1F D1            [10] 4001 	pop	de
   1B20 1A            [ 7] 4002 	ld	a, (de)
   1B21 86            [ 7] 4003 	add	a, (hl)
   1B22 12            [ 7] 4004 	ld	(de), a
   1B23 13            [ 6] 4005 	inc	de
   1B24 1A            [ 7] 4006 	ld	a, (de)
   1B25 23            [ 6] 4007 	inc	hl
   1B26 8E            [ 7] 4008 	adc	a, (hl)
   1B27 12            [ 7] 4009 	ld	(de), a
   1B28 13            [ 6] 4010 	inc	de
   1B29 1A            [ 7] 4011 	ld	a, (de)
   1B2A 23            [ 6] 4012 	inc	hl
   1B2B 8E            [ 7] 4013 	adc	a, (hl)
   1B2C 12            [ 7] 4014 	ld	(de), a
   1B2D 13            [ 6] 4015 	inc	de
   1B2E 1A            [ 7] 4016 	ld	a, (de)
   1B2F 23            [ 6] 4017 	inc	hl
   1B30 8E            [ 7] 4018 	adc	a, (hl)
   1B31 12            [ 7] 4019 	ld	(de), a
   1B32 D1            [10] 4020 	pop	de
                           4021 ;src/game.c:946: ty += (LINE_P_H * 2);
   1B33 78            [ 4] 4022 	ld	a, b
   1B34 C6 0C         [ 7] 4023 	add	a, #0x0c
   1B36 47            [ 4] 4024 	ld	b, a
                           4025 ;src/game.c:947: v_print_c(g_strings[93], ty, FONT_RED);
   1B37 ED 5B 0C 6A   [20] 4026 	ld	de, (#_g_strings + 186)
   1B3B C5            [11] 4027 	push	bc
   1B3C AF            [ 4] 4028 	xor	a, a
   1B3D F5            [11] 4029 	push	af
   1B3E 33            [ 6] 4030 	inc	sp
   1B3F C5            [11] 4031 	push	bc
   1B40 33            [ 6] 4032 	inc	sp
   1B41 D5            [11] 4033 	push	de
   1B42 CD DC 32      [17] 4034 	call	_v_print_c
   1B45 F1            [10] 4035 	pop	af
   1B46 F1            [10] 4036 	pop	af
   1B47 C1            [10] 4037 	pop	bc
                           4038 ;src/game.c:948: ty += LINE_P_H + 2;
   1B48 78            [ 4] 4039 	ld	a, b
   1B49 C6 08         [ 7] 4040 	add	a, #0x08
   1B4B 47            [ 4] 4041 	ld	b, a
                           4042 ;src/game.c:949: v_print(g_strings[80], l, ty, FONT_BLUE);
   1B4C ED 5B F2 69   [20] 4043 	ld	de, (#(_g_strings + 0x00a0) + 0)
   1B50 C5            [11] 4044 	push	bc
   1B51 3E 01         [ 7] 4045 	ld	a, #0x01
   1B53 F5            [11] 4046 	push	af
   1B54 33            [ 6] 4047 	inc	sp
   1B55 C5            [11] 4048 	push	bc
   1B56 33            [ 6] 4049 	inc	sp
   1B57 3E 1E         [ 7] 4050 	ld	a, #0x1e
   1B59 F5            [11] 4051 	push	af
   1B5A 33            [ 6] 4052 	inc	sp
   1B5B D5            [11] 4053 	push	de
   1B5C CD 68 33      [17] 4054 	call	_v_print
   1B5F F1            [10] 4055 	pop	af
   1B60 F1            [10] 4056 	pop	af
   1B61 33            [ 6] 4057 	inc	sp
   1B62 2A 68 A0      [16] 4058 	ld	hl, (_g_current_score + 2)
   1B65 E5            [11] 4059 	push	hl
   1B66 2A 66 A0      [16] 4060 	ld	hl, (_g_current_score)
   1B69 E5            [11] 4061 	push	hl
   1B6A CD F5 2A      [17] 4062 	call	_u_get_width
   1B6D F1            [10] 4063 	pop	af
   1B6E F1            [10] 4064 	pop	af
   1B6F C1            [10] 4065 	pop	bc
                           4066 ;src/game.c:951: v_print_n(g_current_score, l + (20 - (width * 2)), ty, FONT_BLUE);
   1B70 CB 25         [ 8] 4067 	sla	l
   1B72 3E 14         [ 7] 4068 	ld	a, #0x14
   1B74 95            [ 4] 4069 	sub	a, l
   1B75 C6 1E         [ 7] 4070 	add	a, #0x1e
   1B77 57            [ 4] 4071 	ld	d, a
   1B78 FD 21 66 A0   [14] 4072 	ld	iy, #_g_current_score
   1B7C FD 7E 00      [19] 4073 	ld	a, 0 (iy)
   1B7F DD 77 F8      [19] 4074 	ld	-8 (ix), a
   1B82 FD 7E 01      [19] 4075 	ld	a, 1 (iy)
   1B85 DD 77 F9      [19] 4076 	ld	-7 (ix), a
   1B88 FD 7E 02      [19] 4077 	ld	a, 2 (iy)
   1B8B DD 77 FA      [19] 4078 	ld	-6 (ix), a
   1B8E FD 7E 03      [19] 4079 	ld	a, 3 (iy)
   1B91 DD 77 FB      [19] 4080 	ld	-5 (ix), a
   1B94 DD 36 FC 00   [19] 4081 	ld	-4 (ix), #0x00
   1B98 DD 36 FD 00   [19] 4082 	ld	-3 (ix), #0x00
   1B9C DD 36 FE 00   [19] 4083 	ld	-2 (ix), #0x00
   1BA0 DD 36 FF 00   [19] 4084 	ld	-1 (ix), #0x00
   1BA4 3E 01         [ 7] 4085 	ld	a, #0x01
   1BA6 F5            [11] 4086 	push	af
   1BA7 33            [ 6] 4087 	inc	sp
   1BA8 4A            [ 4] 4088 	ld	c, d
   1BA9 C5            [11] 4089 	push	bc
   1BAA DD 66 FF      [19] 4090 	ld	h, -1 (ix)
   1BAD DD 6E FE      [19] 4091 	ld	l, -2 (ix)
   1BB0 E5            [11] 4092 	push	hl
   1BB1 DD 66 FD      [19] 4093 	ld	h, -3 (ix)
   1BB4 DD 6E FC      [19] 4094 	ld	l, -4 (ix)
   1BB7 E5            [11] 4095 	push	hl
   1BB8 DD 66 FB      [19] 4096 	ld	h, -5 (ix)
   1BBB DD 6E FA      [19] 4097 	ld	l, -6 (ix)
   1BBE E5            [11] 4098 	push	hl
   1BBF DD 66 F9      [19] 4099 	ld	h, -7 (ix)
   1BC2 DD 6E F8      [19] 4100 	ld	l, -8 (ix)
   1BC5 E5            [11] 4101 	push	hl
   1BC6 CD 0E 33      [17] 4102 	call	_v_print_n
   1BC9 21 0B 00      [10] 4103 	ld	hl, #11
   1BCC 39            [11] 4104 	add	hl, sp
   1BCD F9            [ 6] 4105 	ld	sp, hl
   1BCE DD F9         [10] 4106 	ld	sp, ix
   1BD0 DD E1         [14] 4107 	pop	ix
   1BD2 C9            [10] 4108 	ret
                           4109 ;src/game.c:954: static void g_explode_player(void) {
                           4110 ;	---------------------------------
                           4111 ; Function g_explode_player
                           4112 ; ---------------------------------
   1BD3                    4113 _g_explode_player:
                           4114 ;src/game.c:956: cpct_setBorder(HW_BRIGHT_RED);
   1BD3 21 10 0C      [10] 4115 	ld	hl, #0x0c10
   1BD6 E5            [11] 4116 	push	hl
   1BD7 CD 43 8D      [17] 4117 	call	_cpct_setPALColour
                           4118 ;src/game.c:957: PlaySFX(5, CHANNEL_A, MAX_VOL);
   1BDA 21 00 00      [10] 4119 	ld	hl, #0x0000
   1BDD E5            [11] 4120 	push	hl
   1BDE 3E 05         [ 7] 4121 	ld	a, #0x05
   1BE0 F5            [11] 4122 	push	af
   1BE1 33            [ 6] 4123 	inc	sp
   1BE2 CD EF 68      [17] 4124 	call	_PlaySFX
   1BE5 F1            [10] 4125 	pop	af
   1BE6 33            [ 6] 4126 	inc	sp
                           4127 ;src/game.c:958: g_player.explode = true;
   1BE7 21 F8 9F      [10] 4128 	ld	hl, #(_g_player + 0x0008)
   1BEA 36 01         [10] 4129 	ld	(hl), #0x01
                           4130 ;src/game.c:959: g_player.explode_f = 0;
   1BEC 21 F9 9F      [10] 4131 	ld	hl, #(_g_player + 0x0009)
   1BEF 36 00         [10] 4132 	ld	(hl), #0x00
                           4133 ;src/game.c:960: v_draw_player_bb(r_px, r_py);
   1BF1 3A 6F A0      [13] 4134 	ld	a, (_r_py)
   1BF4 F5            [11] 4135 	push	af
   1BF5 33            [ 6] 4136 	inc	sp
   1BF6 3A 6E A0      [13] 4137 	ld	a, (_r_px)
   1BF9 F5            [11] 4138 	push	af
   1BFA 33            [ 6] 4139 	inc	sp
   1BFB CD 46 3E      [17] 4140 	call	_v_draw_player_bb
   1BFE F1            [10] 4141 	pop	af
                           4142 ;src/game.c:961: v_draw_player();
   1BFF CD E5 35      [17] 4143 	call	_v_draw_player
                           4144 ;src/game.c:962: while (g_player.explode_f < 5) {
   1C02                    4145 00103$:
   1C02 3A F9 9F      [13] 4146 	ld	a, (#(_g_player + 0x0009) + 0)
   1C05 D6 05         [ 7] 4147 	sub	a, #0x05
   1C07 30 2B         [12] 4148 	jr	NC,00105$
                           4149 ;src/game.c:964: if (g_frame_c % FC_EXPLODE == 0) {
   1C09 3E 0F         [ 7] 4150 	ld	a, #0x0f
   1C0B F5            [11] 4151 	push	af
   1C0C 33            [ 6] 4152 	inc	sp
   1C0D 3A 8D A2      [13] 4153 	ld	a, (_g_frame_c)
   1C10 F5            [11] 4154 	push	af
   1C11 33            [ 6] 4155 	inc	sp
   1C12 CD 3C 8E      [17] 4156 	call	__moduchar
   1C15 F1            [10] 4157 	pop	af
   1C16 7D            [ 4] 4158 	ld	a, l
   1C17 B7            [ 4] 4159 	or	a, a
   1C18 20 E8         [12] 4160 	jr	NZ,00103$
                           4161 ;src/game.c:965: v_draw_player_bb(r_px, r_py);
   1C1A 3A 6F A0      [13] 4162 	ld	a, (_r_py)
   1C1D F5            [11] 4163 	push	af
   1C1E 33            [ 6] 4164 	inc	sp
   1C1F 3A 6E A0      [13] 4165 	ld	a, (_r_px)
   1C22 F5            [11] 4166 	push	af
   1C23 33            [ 6] 4167 	inc	sp
   1C24 CD 46 3E      [17] 4168 	call	_v_draw_player_bb
   1C27 F1            [10] 4169 	pop	af
                           4170 ;src/game.c:966: v_draw_player();
   1C28 CD E5 35      [17] 4171 	call	_v_draw_player
                           4172 ;src/game.c:967: ++g_player.explode_f;
   1C2B 3A F9 9F      [13] 4173 	ld	a, (#(_g_player + 0x0009) + 0)
   1C2E 3C            [ 4] 4174 	inc	a
   1C2F 32 F9 9F      [13] 4175 	ld	(#(_g_player + 0x0009)),a
   1C32 18 CE         [12] 4176 	jr	00103$
   1C34                    4177 00105$:
                           4178 ;src/game.c:970: cpct_setBorder(HW_BLACK);
   1C34 21 10 14      [10] 4179 	ld	hl, #0x1410
   1C37 E5            [11] 4180 	push	hl
   1C38 CD 43 8D      [17] 4181 	call	_cpct_setPALColour
   1C3B C9            [10] 4182 	ret
                           4183 ;src/game.c:973: static bool g_bolts_need_redraw(void) {
                           4184 ;	---------------------------------
                           4185 ; Function g_bolts_need_redraw
                           4186 ; ---------------------------------
   1C3C                    4187 _g_bolts_need_redraw:
                           4188 ;src/game.c:975: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1C3C 0E 00         [ 7] 4189 	ld	c, #0x00
   1C3E                    4190 00106$:
   1C3E 3E 03         [ 7] 4191 	ld	a, #0x03
   1C40 91            [ 4] 4192 	sub	a, c
   1C41 E2 46 1C      [10] 4193 	jp	PO, 00122$
   1C44 EE 80         [ 7] 4194 	xor	a, #0x80
   1C46                    4195 00122$:
   1C46 FA 74 1C      [10] 4196 	jp	M, 00104$
                           4197 ;src/game.c:976: if (g_bolts[i].dp || g_bolts[i].dc)
   1C49 11 0B 9E      [10] 4198 	ld	de, #_g_bolts+0
   1C4C 79            [ 4] 4199 	ld	a, c
   1C4D CB 07         [ 8] 4200 	rlc	a
   1C4F 9F            [ 4] 4201 	sbc	a, a
   1C50 47            [ 4] 4202 	ld	b, a
   1C51 69            [ 4] 4203 	ld	l, c
   1C52 60            [ 4] 4204 	ld	h, b
   1C53 29            [11] 4205 	add	hl, hl
   1C54 09            [11] 4206 	add	hl, bc
   1C55 29            [11] 4207 	add	hl, hl
   1C56 09            [11] 4208 	add	hl, bc
   1C57 29            [11] 4209 	add	hl, hl
   1C58 19            [11] 4210 	add	hl,de
   1C59 EB            [ 4] 4211 	ex	de,hl
   1C5A D5            [11] 4212 	push	de
   1C5B FD E1         [14] 4213 	pop	iy
   1C5D FD 46 08      [19] 4214 	ld	b, 8 (iy)
   1C60 CB 40         [ 8] 4215 	bit	0, b
   1C62 20 0A         [12] 4216 	jr	NZ,00101$
   1C64 D5            [11] 4217 	push	de
   1C65 FD E1         [14] 4218 	pop	iy
   1C67 FD 5E 0B      [19] 4219 	ld	e, 11 (iy)
   1C6A CB 43         [ 8] 4220 	bit	0, e
   1C6C 28 03         [12] 4221 	jr	Z,00107$
   1C6E                    4222 00101$:
                           4223 ;src/game.c:977: return true;
   1C6E 2E 01         [ 7] 4224 	ld	l, #0x01
   1C70 C9            [10] 4225 	ret
   1C71                    4226 00107$:
                           4227 ;src/game.c:975: for (dir_t i = DIR_NORTH; i <= DIR_WEST; i++) {
   1C71 0C            [ 4] 4228 	inc	c
   1C72 18 CA         [12] 4229 	jr	00106$
   1C74                    4230 00104$:
                           4231 ;src/game.c:979: return false;
   1C74 2E 00         [ 7] 4232 	ld	l, #0x00
   1C76 C9            [10] 4233 	ret
                           4234 	.area _CODE
                           4235 	.area _INITIALIZER
   A321                    4236 __xinit__g_int_idx:
   A321 00                 4237 	.db #0x00	; 0
   A322                    4238 __xinit__g_frame_c:
   A322 00                 4239 	.db #0x00	; 0
   A323                    4240 __xinit__g_bolt_count:
   A323 00                 4241 	.db #0x00	; 0
                           4242 	.area _CABS (ABS)
