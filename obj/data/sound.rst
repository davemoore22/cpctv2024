                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module sound
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _PLAYER_ARKOS_STOP
                             12 	.globl _PLAYER_ARKOS_PLAY
                             13 	.globl _PLAYER_ARKOS_INIT
                             14 	.globl _PLAYER_ARKOS_PLAYSOUNDEFFECT
                             15 	.globl _PLAYER_ARKOS_INITSOUNDEFFECTS
                             16 	.globl __songNumber
                             17 	.globl __songChanged
                             18 	.globl __fxVolume
                             19 	.globl __fxChannel
                             20 	.globl __fxNumber
                             21 	.globl __fxChanged
                             22 	.globl __currentMusic
                             23 	.globl _InitSound
                             24 	.globl _InitSFX
                             25 	.globl _InitMusic
                             26 	.globl _PlaySFX
                             27 	.globl _PlayMusic
                             28 	.globl _PlaySound
                             29 	.globl _StopMusic
                             30 ;--------------------------------------------------------
                             31 ; special function registers
                             32 ;--------------------------------------------------------
                             33 ;--------------------------------------------------------
                             34 ; ram data
                             35 ;--------------------------------------------------------
                             36 	.area _DATA
   A284                      37 __currentMusic::
   A284                      38 	.ds 2
   A286                      39 __fxChanged::
   A286                      40 	.ds 1
   A287                      41 __fxNumber::
   A287                      42 	.ds 1
   A288                      43 __fxChannel::
   A288                      44 	.ds 1
   A289                      45 __fxVolume::
   A289                      46 	.ds 1
   A28A                      47 __songChanged::
   A28A                      48 	.ds 1
   A28B                      49 __songNumber::
   A28B                      50 	.ds 1
                             51 ;--------------------------------------------------------
                             52 ; ram data
                             53 ;--------------------------------------------------------
                             54 	.area _INITIALIZED
                             55 ;--------------------------------------------------------
                             56 ; absolute external ram data
                             57 ;--------------------------------------------------------
                             58 	.area _DABS (ABS)
                             59 ;--------------------------------------------------------
                             60 ; global & static initialisations
                             61 ;--------------------------------------------------------
                             62 	.area _HOME
                             63 	.area _GSINIT
                             64 	.area _GSFINAL
                             65 	.area _GSINIT
                             66 ;--------------------------------------------------------
                             67 ; Home
                             68 ;--------------------------------------------------------
                             69 	.area _HOME
                             70 	.area _HOME
                             71 ;--------------------------------------------------------
                             72 ; code
                             73 ;--------------------------------------------------------
                             74 	.area _CODE
                             75 ;src/data/sound.c:48: void InitSound()
                             76 ;	---------------------------------
                             77 ; Function InitSound
                             78 ; ---------------------------------
   68BD                      79 _InitSound::
                             80 ;src/data/sound.c:50: _fxChanged = 0;
   68BD 21 86 A2      [10]   81 	ld	hl,#__fxChanged + 0
   68C0 36 00         [10]   82 	ld	(hl), #0x00
                             83 ;src/data/sound.c:51: _songChanged = 0;
   68C2 21 8A A2      [10]   84 	ld	hl,#__songChanged + 0
   68C5 36 00         [10]   85 	ld	(hl), #0x00
                             86 ;src/data/sound.c:53: InitSFX(&SOUNDEFFECTS_SOUNDEFFECTS);
   68C7 21 85 84      [10]   87 	ld	hl, #_SOUNDEFFECTS_SOUNDEFFECTS
   68CA E5            [11]   88 	push	hl
   68CB CD D7 68      [17]   89 	call	_InitSFX
                             90 ;src/data/sound.c:54: InitMusic(&AHARMLESSGRENADE_START);
   68CE 21 72 80      [10]   91 	ld	hl, #_AHARMLESSGRENADE_START
   68D1 E3            [19]   92 	ex	(sp),hl
   68D2 CD DE 68      [17]   93 	call	_InitMusic
   68D5 F1            [10]   94 	pop	af
   68D6 C9            [10]   95 	ret
                             96 ;src/data/sound.c:62: void InitSFX(void* sfx_SoundEffects)
                             97 ;	---------------------------------
                             98 ; Function InitSFX
                             99 ; ---------------------------------
   68D7                     100 _InitSFX::
                            101 ;src/data/sound.c:64: PLAYER_ARKOS_INITSOUNDEFFECTS(sfx_SoundEffects);
   68D7 C1            [10]  102 	pop	bc
   68D8 E1            [10]  103 	pop	hl
   68D9 E5            [11]  104 	push	hl
   68DA C5            [11]  105 	push	bc
   68DB C3 68 8C      [10]  106 	jp  _PLAYER_ARKOS_INITSOUNDEFFECTS
                            107 ;src/data/sound.c:72: void InitMusic(void* music)
                            108 ;	---------------------------------
                            109 ; Function InitMusic
                            110 ; ---------------------------------
   68DE                     111 _InitMusic::
                            112 ;src/data/sound.c:74: _currentMusic = music;
   68DE 21 02 00      [10]  113 	ld	hl, #2+0
   68E1 39            [11]  114 	add	hl, sp
   68E2 7E            [ 7]  115 	ld	a, (hl)
   68E3 32 84 A2      [13]  116 	ld	(#__currentMusic + 0),a
   68E6 21 03 00      [10]  117 	ld	hl, #2+1
   68E9 39            [11]  118 	add	hl, sp
   68EA 7E            [ 7]  119 	ld	a, (hl)
   68EB 32 85 A2      [13]  120 	ld	(#__currentMusic + 1),a
   68EE C9            [10]  121 	ret
                            122 ;src/data/sound.c:82: void PlaySFX(u8 fxNumber, u8 channel, u8 volume)
                            123 ;	---------------------------------
                            124 ; Function PlaySFX
                            125 ; ---------------------------------
   68EF                     126 _PlaySFX::
                            127 ;src/data/sound.c:84: _fxNumber = fxNumber;
   68EF 21 02 00      [10]  128 	ld	hl, #2+0
   68F2 39            [11]  129 	add	hl, sp
   68F3 7E            [ 7]  130 	ld	a, (hl)
   68F4 32 87 A2      [13]  131 	ld	(#__fxNumber + 0),a
                            132 ;src/data/sound.c:85: _fxChannel = channel;
   68F7 21 03 00      [10]  133 	ld	hl, #3+0
   68FA 39            [11]  134 	add	hl, sp
   68FB 7E            [ 7]  135 	ld	a, (hl)
   68FC 32 88 A2      [13]  136 	ld	(#__fxChannel + 0),a
                            137 ;src/data/sound.c:86: _fxVolume = volume;
   68FF 21 04 00      [10]  138 	ld	hl, #4+0
   6902 39            [11]  139 	add	hl, sp
   6903 7E            [ 7]  140 	ld	a, (hl)
   6904 32 89 A2      [13]  141 	ld	(#__fxVolume + 0),a
                            142 ;src/data/sound.c:88: _fxChanged = 1;
   6907 21 86 A2      [10]  143 	ld	hl,#__fxChanged + 0
   690A 36 01         [10]  144 	ld	(hl), #0x01
   690C C9            [10]  145 	ret
                            146 ;src/data/sound.c:96: void PlayMusic(u8 songNumber)
                            147 ;	---------------------------------
                            148 ; Function PlayMusic
                            149 ; ---------------------------------
   690D                     150 _PlayMusic::
                            151 ;src/data/sound.c:98: _songChanged = 1;
   690D 21 8A A2      [10]  152 	ld	hl,#__songChanged + 0
   6910 36 01         [10]  153 	ld	(hl), #0x01
   6912 C9            [10]  154 	ret
                            155 ;src/data/sound.c:106: void PlaySound()
                            156 ;	---------------------------------
                            157 ; Function PlaySound
                            158 ; ---------------------------------
   6913                     159 _PlaySound::
                            160 ;src/data/sound.c:108: if (_fxChanged)
   6913 3A 86 A2      [13]  161 	ld	a,(#__fxChanged + 0)
   6916 B7            [ 4]  162 	or	a, a
   6917 28 19         [12]  163 	jr	Z,00102$
                            164 ;src/data/sound.c:110: PLAYER_ARKOS_PLAYSOUNDEFFECT(_fxNumber, _fxChannel, _fxVolume);
   6919 21 87 A2      [10]  165 	ld	hl,#__fxNumber + 0
   691C 4E            [ 7]  166 	ld	c, (hl)
   691D 06 00         [ 7]  167 	ld	b, #0x00
   691F 3A 89 A2      [13]  168 	ld	a, (__fxVolume)
   6922 F5            [11]  169 	push	af
   6923 33            [ 6]  170 	inc	sp
   6924 3A 88 A2      [13]  171 	ld	a, (__fxChannel)
   6927 F5            [11]  172 	push	af
   6928 33            [ 6]  173 	inc	sp
   6929 C5            [11]  174 	push	bc
   692A CD 6B 8C      [17]  175 	call	_PLAYER_ARKOS_PLAYSOUNDEFFECT
                            176 ;src/data/sound.c:111: _fxChanged = 0;
   692D 21 86 A2      [10]  177 	ld	hl,#__fxChanged + 0
   6930 36 00         [10]  178 	ld	(hl), #0x00
   6932                     179 00102$:
                            180 ;src/data/sound.c:114: if (_songChanged)
   6932 3A 8A A2      [13]  181 	ld	a,(#__songChanged + 0)
   6935 B7            [ 4]  182 	or	a, a
   6936 28 13         [12]  183 	jr	Z,00104$
                            184 ;src/data/sound.c:116: PLAYER_ARKOS_INIT(_currentMusic, _songNumber);
   6938 21 8B A2      [10]  185 	ld	hl,#__songNumber + 0
   693B 4E            [ 7]  186 	ld	c, (hl)
   693C 06 00         [ 7]  187 	ld	b, #0x00
   693E C5            [11]  188 	push	bc
   693F 2A 84 A2      [16]  189 	ld	hl, (__currentMusic)
   6942 E5            [11]  190 	push	hl
   6943 CD 77 8C      [17]  191 	call	_PLAYER_ARKOS_INIT
                            192 ;src/data/sound.c:117: _songChanged = 0;
   6946 21 8A A2      [10]  193 	ld	hl,#__songChanged + 0
   6949 36 00         [10]  194 	ld	(hl), #0x00
   694B                     195 00104$:
                            196 ;src/data/sound.c:120: PLAYER_ARKOS_PLAY();
   694B CD 82 8C      [17]  197 	call	_PLAYER_ARKOS_PLAY
   694E C9            [10]  198 	ret
                            199 ;src/data/sound.c:123: void StopMusic() {
                            200 ;	---------------------------------
                            201 ; Function StopMusic
                            202 ; ---------------------------------
   694F                     203 _StopMusic::
                            204 ;src/data/sound.c:124: PLAYER_ARKOS_STOP();
   694F C3 7F 8C      [10]  205 	jp  _PLAYER_ARKOS_STOP
                            206 	.area _CODE
                            207 	.area _INITIALIZER
                            208 	.area _CABS (ABS)
