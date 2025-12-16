                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module strings
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _g_strings
                             12 ;--------------------------------------------------------
                             13 ; special function registers
                             14 ;--------------------------------------------------------
                             15 ;--------------------------------------------------------
                             16 ; ram data
                             17 ;--------------------------------------------------------
                             18 	.area _DATA
                             19 ;--------------------------------------------------------
                             20 ; ram data
                             21 ;--------------------------------------------------------
                             22 	.area _INITIALIZED
                             23 ;--------------------------------------------------------
                             24 ; absolute external ram data
                             25 ;--------------------------------------------------------
                             26 	.area _DABS (ABS)
                             27 ;--------------------------------------------------------
                             28 ; global & static initialisations
                             29 ;--------------------------------------------------------
                             30 	.area _HOME
                             31 	.area _GSINIT
                             32 	.area _GSFINAL
                             33 	.area _GSINIT
                             34 ;--------------------------------------------------------
                             35 ; Home
                             36 ;--------------------------------------------------------
                             37 	.area _HOME
                             38 	.area _HOME
                             39 ;--------------------------------------------------------
                             40 ; code
                             41 ;--------------------------------------------------------
                             42 	.area _CODE
                             43 	.area _CODE
   6952                      44 _g_strings:
   6952 42 6A                45 	.dw __str_0
   6954 4E 6A                46 	.dw __str_1
   6956 6A 6A                47 	.dw __str_2
   6958 83 6A                48 	.dw __str_3
   695A A3 6A                49 	.dw __str_4
   695C BF 6A                50 	.dw __str_5
   695E CC 6A                51 	.dw __str_6
   6960 D4 6A                52 	.dw __str_7
   6962 E8 6A                53 	.dw __str_8
   6964 E8 6A                54 	.dw __str_8
   6966 E9 6A                55 	.dw __str_9
   6968 EC 6A                56 	.dw __str_10
   696A EF 6A                57 	.dw __str_11
   696C F2 6A                58 	.dw __str_12
   696E F5 6A                59 	.dw __str_13
   6970 F8 6A                60 	.dw __str_14
   6972 FB 6A                61 	.dw __str_15
   6974 09 6B                62 	.dw __str_16
   6976 1A 6B                63 	.dw __str_17
   6978 28 6B                64 	.dw __str_18
   697A 3A 6B                65 	.dw __str_19
   697C 44 6B                66 	.dw __str_20
   697E E8 6A                67 	.dw __str_8
   6980 E8 6A                68 	.dw __str_8
   6982 E8 6A                69 	.dw __str_8
   6984 E8 6A                70 	.dw __str_8
   6986 E8 6A                71 	.dw __str_8
   6988 49 6B                72 	.dw __str_21
   698A 54 6B                73 	.dw __str_22
   698C 5F 6B                74 	.dw __str_23
   698E 73 6B                75 	.dw __str_24
   6990 92 6B                76 	.dw __str_25
   6992 AD 6B                77 	.dw __str_26
   6994 CD 6B                78 	.dw __str_27
   6996 EB 6B                79 	.dw __str_28
   6998 E8 6A                80 	.dw __str_8
   699A 03 6C                81 	.dw __str_29
   699C 22 6C                82 	.dw __str_30
   699E 40 6C                83 	.dw __str_31
   69A0 5C 6C                84 	.dw __str_32
   69A2 7A 6C                85 	.dw __str_33
   69A4 9A 6C                86 	.dw __str_34
   69A6 B4 6C                87 	.dw __str_35
   69A8 CF 6C                88 	.dw __str_36
   69AA E8 6A                89 	.dw __str_8
   69AC E8 6A                90 	.dw __str_8
   69AE E8 6A                91 	.dw __str_8
   69B0 E8 6A                92 	.dw __str_8
   69B2 E4 6C                93 	.dw __str_37
   69B4 F1 6C                94 	.dw __str_38
   69B6 FB 6A                95 	.dw __str_15
   69B8 FF 6C                96 	.dw __str_39
   69BA 03 6D                97 	.dw __str_40
   69BC 09 6D                98 	.dw __str_41
   69BE 0E 6D                99 	.dw __str_42
   69C0 15 6D               100 	.dw __str_43
   69C2 1C 6D               101 	.dw __str_44
   69C4 36 6D               102 	.dw __str_45
   69C6 50 6D               103 	.dw __str_46
   69C8 6A 6D               104 	.dw __str_47
   69CA 84 6D               105 	.dw __str_48
   69CC 9E 6D               106 	.dw __str_49
   69CE B8 6D               107 	.dw __str_50
   69D0 BE 6D               108 	.dw __str_51
   69D2 C4 6D               109 	.dw __str_52
   69D4 CA 6D               110 	.dw __str_53
   69D6 D0 6D               111 	.dw __str_54
   69D8 E8 6A               112 	.dw __str_8
   69DA E8 6A               113 	.dw __str_8
   69DC E8 6A               114 	.dw __str_8
   69DE E0 6D               115 	.dw __str_55
   69E0 E6 6D               116 	.dw __str_56
   69E2 EB 6D               117 	.dw __str_57
   69E4 F6 6D               118 	.dw __str_58
   69E6 01 6E               119 	.dw __str_59
   69E8 12 6E               120 	.dw __str_60
   69EA E8 6A               121 	.dw __str_8
   69EC E8 6A               122 	.dw __str_8
   69EE E8 6A               123 	.dw __str_8
   69F0 E8 6A               124 	.dw __str_8
   69F2 54 6B               125 	.dw __str_22
   69F4 2A 6E               126 	.dw __str_61
   69F6 2E 6E               127 	.dw __str_62
   69F8 32 6E               128 	.dw __str_63
   69FA 36 6E               129 	.dw __str_64
   69FC 3A 6E               130 	.dw __str_65
   69FE 3C 6E               131 	.dw __str_66
   6A00 E8 6A               132 	.dw __str_8
   6A02 E8 6A               133 	.dw __str_8
   6A04 E8 6A               134 	.dw __str_8
   6A06 3F 6E               135 	.dw __str_67
   6A08 4D 6E               136 	.dw __str_68
   6A0A 54 6E               137 	.dw __str_69
   6A0C 60 6E               138 	.dw __str_70
   6A0E 6D 6E               139 	.dw __str_71
   6A10 7A 6E               140 	.dw __str_72
   6A12 E8 6A               141 	.dw __str_8
   6A14 E8 6A               142 	.dw __str_8
   6A16 E8 6A               143 	.dw __str_8
   6A18 E8 6A               144 	.dw __str_8
   6A1A 01 6E               145 	.dw __str_59
   6A1C 8C 6E               146 	.dw __str_73
   6A1E AC 6E               147 	.dw __str_74
   6A20 C1 6E               148 	.dw __str_75
   6A22 E8 6A               149 	.dw __str_8
   6A24 E8 6A               150 	.dw __str_8
   6A26 E8 6A               151 	.dw __str_8
   6A28 E8 6A               152 	.dw __str_8
   6A2A E8 6A               153 	.dw __str_8
   6A2C E8 6A               154 	.dw __str_8
   6A2E C5 6E               155 	.dw __str_76
   6A30 D2 6E               156 	.dw __str_77
   6A32 DE 6E               157 	.dw __str_78
   6A34 EC 6E               158 	.dw __str_79
   6A36 F8 6E               159 	.dw __str_80
   6A38 04 6F               160 	.dw __str_81
   6A3A 11 6F               161 	.dw __str_82
   6A3C 1C 6F               162 	.dw __str_83
   6A3E 2A 6F               163 	.dw __str_84
   6A40 36 6F               164 	.dw __str_85
   6A42                     165 __str_0:
   6A42 41 20 52 45 4D 41   166 	.ascii "A REMAKE BY"
        4B 45 20 42 59
   6A4D 00                  167 	.db 0x00
   6A4E                     168 __str_1:
   6A4E 20 20 44 41 56 45   169 	.ascii "  DAVE MOORE (C) 2024/2025 "
        20 4D 4F 4F 52 45
        20 28 43 29 20 32
        30 32 34 2F 32 30
        32 35 20
   6A69 00                  170 	.db 0x00
   6A6A                     171 __str_2:
   6A6A 42 41 53 45 44 20   172 	.ascii "BASED ON TRANSVERSION BY"
        4F 4E 20 54 52 41
        4E 53 56 45 52 53
        49 4F 4E 20 42 59
   6A82 00                  173 	.db 0x00
   6A83                     174 __str_3:
   6A83 43 2E 20 46 2E 20   175 	.ascii "C. F. URQUHART AND N. PIERPOINT"
        55 52 51 55 48 41
        52 54 20 41 4E 44
        20 4E 2E 20 50 49
        45 52 50 4F 49 4E
        54
   6AA2 00                  176 	.db 0x00
   6AA3                     177 __str_4:
   6AA3 28 43 29 20 4F 43   178 	.ascii "(C) OCEAN SOFTWARE LTD 1983"
        45 41 4E 20 53 4F
        46 54 57 41 52 45
        20 4C 54 44 20 31
        39 38 33
   6ABE 00                  179 	.db 0x00
   6ABF                     180 __str_5:
   6ABF 4D 55 53 49 43 2F   181 	.ascii "MUSIC/SFX BY"
        53 46 58 20 42 59
   6ACB 00                  182 	.db 0x00
   6ACC                     183 __str_6:
   6ACC 54 41 52 47 48 41   184 	.ascii "TARGHAN"
        4E
   6AD3 00                  185 	.db 0x00
   6AD4                     186 __str_7:
   6AD4 4D 41 44 45 20 57   187 	.ascii "MADE WITH CPCTELERA"
        49 54 48 20 43 50
        43 54 45 4C 45 52
        41
   6AE7 00                  188 	.db 0x00
   6AE8                     189 __str_8:
   6AE8 00                  190 	.db 0x00
   6AE9                     191 __str_9:
   6AE9 31 2E               192 	.ascii "1."
   6AEB 00                  193 	.db 0x00
   6AEC                     194 __str_10:
   6AEC 32 2E               195 	.ascii "2."
   6AEE 00                  196 	.db 0x00
   6AEF                     197 __str_11:
   6AEF 33 2E               198 	.ascii "3."
   6AF1 00                  199 	.db 0x00
   6AF2                     200 __str_12:
   6AF2 34 2E               201 	.ascii "4."
   6AF4 00                  202 	.db 0x00
   6AF5                     203 __str_13:
   6AF5 39 2E               204 	.ascii "9."
   6AF7 00                  205 	.db 0x00
   6AF8                     206 __str_14:
   6AF8 30 2E               207 	.ascii "0."
   6AFA 00                  208 	.db 0x00
   6AFB                     209 __str_15:
   6AFB 52 45 44 45 46 49   210 	.ascii "REDEFINE KEYS"
        4E 45 20 4B 45 59
        53
   6B08 00                  211 	.db 0x00
   6B09                     212 __str_16:
   6B09 4D 55 53 49 43 2F   213 	.ascii "MUSIC/SFX ON/OFF"
        53 46 58 20 4F 4E
        2F 4F 46 46
   6B19 00                  214 	.db 0x00
   6B1A                     215 __str_17:
   6B1A 53 48 4F 57 20 48   216 	.ascii "SHOW HISCORES"
        49 53 43 4F 52 45
        53
   6B27 00                  217 	.db 0x00
   6B28                     218 __str_18:
   6B28 56 49 45 57 20 49   219 	.ascii "VIEW INSTRUCTIONS"
        4E 53 54 52 55 43
        54 49 4F 4E 53
   6B39 00                  220 	.db 0x00
   6B3A                     221 __str_19:
   6B3A 50 4C 41 59 20 47   222 	.ascii "PLAY GAME"
        41 4D 45
   6B43 00                  223 	.db 0x00
   6B44                     224 __str_20:
   6B44 51 55 49 54         225 	.ascii "QUIT"
   6B48 00                  226 	.db 0x00
   6B49                     227 __str_21:
   6B49 2E 2E 2E 2E 2E 2E   228 	.ascii ".........."
        2E 2E 2E 2E
   6B53 00                  229 	.db 0x00
   6B54                     230 __str_22:
   6B54 30 30 30 30 30 30   231 	.ascii "0000000000"
        30 30 30 30
   6B5E 00                  232 	.db 0x00
   6B5F                     233 __str_23:
   6B5F 54 4F 44 41 59 27   234 	.ascii "TODAY'S HIGH SCORES"
        53 20 48 49 47 48
        20 53 43 4F 52 45
        53
   6B72 00                  235 	.db 0x00
   6B73                     236 __str_24:
   6B73 59 4F 55 52 20 4D   237 	.ascii "YOUR MISSION AS CAPTAIN OF THE"
        49 53 53 49 4F 4E
        20 41 53 20 43 41
        50 54 41 49 4E 20
        4F 46 20 54 48 45
   6B91 00                  238 	.db 0x00
   6B92                     239 __str_25:
   6B92 27 45 4C 49 4D 49   240 	.ascii "'ELIMINAX' IS TO ENTER THE"
        4E 41 58 27 20 49
        53 20 54 4F 20 45
        4E 54 45 52 20 54
        48 45
   6BAC 00                  241 	.db 0x00
   6BAD                     242 __str_26:
   6BAD 47 41 4C 41 43 54   243 	.ascii "GALACTIC GRID AND ELIMINATE THE"
        49 43 20 47 52 49
        44 20 41 4E 44 20
        45 4C 49 4D 49 4E
        41 54 45 20 54 48
        45
   6BCC 00                  244 	.db 0x00
   6BCD                     245 __str_27:
   6BCD 41 4C 49 45 4E 20   246 	.ascii "ALIEN PODS, PASSING OVER THEM"
        50 4F 44 53 2C 20
        50 41 53 53 49 4E
        47 20 4F 56 45 52
        20 54 48 45 4D
   6BEA 00                  247 	.db 0x00
   6BEB                     248 __str_28:
   6BEB 57 49 54 48 20 59   249 	.ascii "WITH YOUR RAYDON FIELD."
        4F 55 52 20 52 41
        59 44 4F 4E 20 46
        49 45 4C 44 2E
   6C02 00                  250 	.db 0x00
   6C03                     251 __str_29:
   6C03 54 48 45 20 47 55   252 	.ascii "THE GUARDIANS WILL TRY TO STOP"
        41 52 44 49 41 4E
        53 20 57 49 4C 4C
        20 54 52 59 20 54
        4F 20 53 54 4F 50
   6C21 00                  253 	.db 0x00
   6C22                     254 __str_30:
   6C22 59 4F 55 20 42 59   255 	.ascii "YOU BY FIRING ALONG BOTH AXES"
        20 46 49 52 49 4E
        47 20 41 4C 4F 4E
        47 20 42 4F 54 48
        20 41 58 45 53
   6C3F 00                  256 	.db 0x00
   6C40                     257 __str_31:
   6C40 4F 46 20 54 48 45   258 	.ascii "OF THE GRID WITH LASERS AND"
        20 47 52 49 44 20
        57 49 54 48 20 4C
        41 53 45 52 53 20
        41 4E 44
   6C5B 00                  259 	.db 0x00
   6C5C                     260 __str_32:
   6C5C 42 4C 41 53 54 45   261 	.ascii "BLASTERS. AS EACH POD AREA IS"
        52 53 2E 20 41 53
        20 45 41 43 48 20
        50 4F 44 20 41 52
        45 41 20 49 53
   6C79 00                  262 	.db 0x00
   6C7A                     263 __str_33:
   6C7A 43 4C 45 41 52 45   264 	.ascii "CLEARED YOU MOVE TO ANOTHER AND"
        44 20 59 4F 55 20
        4D 4F 56 45 20 54
        4F 20 41 4E 4F 54
        48 45 52 20 41 4E
        44
   6C99 00                  265 	.db 0x00
   6C9A                     266 __str_34:
   6C9A 54 48 45 20 47 55   267 	.ascii "THE GUARDIANS BECOME MORE"
        41 52 44 49 41 4E
        53 20 42 45 43 4F
        4D 45 20 4D 4F 52
        45
   6CB3 00                  268 	.db 0x00
   6CB4                     269 __str_35:
   6CB4 56 49 43 49 4F 55   270 	.ascii "VICIOUS IN THE ATTEMPTS TO"
        53 20 49 4E 20 54
        48 45 20 41 54 54
        45 4D 50 54 53 20
        54 4F
   6CCE 00                  271 	.db 0x00
   6CCF                     272 __str_36:
   6CCF 50 52 4F 54 45 43   273 	.ascii "PROTECT THEIR SPAWN!"
        54 20 54 48 45 49
        52 20 53 50 41 57
        4E 21
   6CE3 00                  274 	.db 0x00
   6CE4                     275 __str_37:
   6CE4 49 4E 53 54 52 55   276 	.ascii "INSTRUCTIONS"
        43 54 49 4F 4E 53
   6CF0 00                  277 	.db 0x00
   6CF1                     278 __str_38:
   6CF1 50 52 45 53 53 20   279 	.ascii "PRESS ANY KEY"
        41 4E 59 20 4B 45
        59
   6CFE 00                  280 	.db 0x00
   6CFF                     281 __str_39:
   6CFF 55 50 3A            282 	.ascii "UP:"
   6D02 00                  283 	.db 0x00
   6D03                     284 __str_40:
   6D03 44 4F 57 4E 3A      285 	.ascii "DOWN:"
   6D08 00                  286 	.db 0x00
   6D09                     287 __str_41:
   6D09 4C 45 46 54         288 	.ascii "LEFT"
   6D0D 00                  289 	.db 0x00
   6D0E                     290 __str_42:
   6D0E 52 49 47 48 54 3A   291 	.ascii "RIGHT:"
   6D14 00                  292 	.db 0x00
   6D15                     293 __str_43:
   6D15 50 41 55 53 45 3A   294 	.ascii "PAUSE:"
   6D1B 00                  295 	.db 0x00
   6D1C                     296 __str_44:
   6D1C 20 20 50 52 45 53   297 	.ascii "  PRESS NEW KEY FOR UP:  "
        53 20 4E 45 57 20
        4B 45 59 20 46 4F
        52 20 55 50 3A 20
        20
   6D35 00                  298 	.db 0x00
   6D36                     299 __str_45:
   6D36 20 50 52 45 53 53   300 	.ascii " PRESS NEW KEY FOR DOWN: "
        20 4E 45 57 20 4B
        45 59 20 46 4F 52
        20 44 4F 57 4E 3A
        20
   6D4F 00                  301 	.db 0x00
   6D50                     302 __str_46:
   6D50 20 50 52 45 53 53   303 	.ascii " PRESS NEW KEY FOR LEFT: "
        20 4E 45 57 20 4B
        45 59 20 46 4F 52
        20 4C 45 46 54 3A
        20
   6D69 00                  304 	.db 0x00
   6D6A                     305 __str_47:
   6D6A 20 50 52 45 53 53   306 	.ascii " PRESS NEW KEY FOR RIGHT:"
        20 4E 45 57 20 4B
        45 59 20 46 4F 52
        20 52 49 47 48 54
        3A
   6D83 00                  307 	.db 0x00
   6D84                     308 __str_48:
   6D84 20 50 52 45 53 53   309 	.ascii " PRESS NEW KEY FOR PAUSE:"
        20 4E 45 57 20 4B
        45 59 20 46 4F 52
        20 50 41 55 53 45
        3A
   6D9D 00                  310 	.db 0x00
   6D9E                     311 __str_49:
   6D9E 20 20 20 20 20 20   312 	.ascii "                         "
        20 20 20 20 20 20
        20 20 20 20 20 20
        20 20 20 20 20 20
        20
   6DB7 00                  313 	.db 0x00
   6DB8                     314 __str_50:
   6DB8 20 20 20 55 50      315 	.ascii "   UP"
   6DBD 00                  316 	.db 0x00
   6DBE                     317 __str_51:
   6DBE 20 44 4F 57 4E      318 	.ascii " DOWN"
   6DC3 00                  319 	.db 0x00
   6DC4                     320 __str_52:
   6DC4 20 4C 45 46 54      321 	.ascii " LEFT"
   6DC9 00                  322 	.db 0x00
   6DCA                     323 __str_53:
   6DCA 52 49 47 48 54      324 	.ascii "RIGHT"
   6DCF 00                  325 	.db 0x00
   6DD0                     326 __str_54:
   6DD0 28 45 53 43 20 54   327 	.ascii "(ESC TO CANCEL)"
        4F 20 43 41 4E 43
        45 4C 29
   6DDF 00                  328 	.db 0x00
   6DE0                     329 __str_55:
   6DE0 52 4F 55 4E 44      330 	.ascii "ROUND"
   6DE5 00                  331 	.db 0x00
   6DE6                     332 __str_56:
   6DE6 47 52 49 44         333 	.ascii "GRID"
   6DEA 00                  334 	.db 0x00
   6DEB                     335 __str_57:
   6DEB 47 45 54 20 52 45   336 	.ascii "GET READY!"
        41 44 59 21
   6DF5 00                  337 	.db 0x00
   6DF6                     338 __str_58:
   6DF6 47 41 4D 45 20 4F   339 	.ascii "GAME OVER!"
        56 45 52 21
   6E00 00                  340 	.db 0x00
   6E01                     341 __str_59:
   6E01 43 4F 4E 47 52 41   342 	.ascii "CONGRATULATIONS!"
        54 55 4C 41 54 49
        4F 4E 53 21
   6E11 00                  343 	.db 0x00
   6E12                     344 __str_60:
   6E12 59 4F 55 20 48 41   345 	.ascii "YOU HAVE BEEN DEFEATED!"
        56 45 20 42 45 45
        4E 20 44 45 46 45
        41 54 45 44 21
   6E29 00                  346 	.db 0x00
   6E2A                     347 __str_61:
   6E2A 53 43 3A            348 	.ascii "SC:"
   6E2D 00                  349 	.db 0x00
   6E2E                     350 __str_62:
   6E2E 48 49 3A            351 	.ascii "HI:"
   6E31 00                  352 	.db 0x00
   6E32                     353 __str_63:
   6E32 4C 49 3A            354 	.ascii "LI:"
   6E35 00                  355 	.db 0x00
   6E36                     356 __str_64:
   6E36 4C 56 3A            357 	.ascii "LV:"
   6E39 00                  358 	.db 0x00
   6E3A                     359 __str_65:
   6E3A 2D                  360 	.ascii "-"
   6E3B 00                  361 	.db 0x00
   6E3C                     362 __str_66:
   6E3C 30 30               363 	.ascii "00"
   6E3E 00                  364 	.db 0x00
   6E3F                     365 __str_67:
   6E3F 47 52 49 44 20 43   366 	.ascii "GRID CLEAR!!!"
        4C 45 41 52 21 21
        21
   6E4C 00                  367 	.db 0x00
   6E4D                     368 __str_68:
   6E4D 53 43 4F 52 45 3A   369 	.ascii "SCORE:"
   6E53 00                  370 	.db 0x00
   6E54                     371 __str_69:
   6E54 54 49 4D 45 20 42   372 	.ascii "TIME BONUS:"
        4F 4E 55 53 3A
   6E5F 00                  373 	.db 0x00
   6E60                     374 __str_70:
   6E60 54 4F 54 41 4C 20   375 	.ascii "TOTAL SCORE:"
        53 43 4F 52 45 3A
   6E6C 00                  376 	.db 0x00
   6E6D                     377 __str_71:
   6E6D 47 41 4D 45 20 50   378 	.ascii "GAME PAUSED!"
        41 55 53 45 44 21
   6E79 00                  379 	.db 0x00
   6E7A                     380 __str_72:
   6E7A 53 50 41 43 45 20   381 	.ascii "SPACE TO CONTINUE"
        54 4F 20 43 4F 4E
        54 49 4E 55 45
   6E8B 00                  382 	.db 0x00
   6E8C                     383 __str_73:
   6E8C 59 4F 55 20 48 41   384 	.ascii "YOU HAVE ACHIEVED A HIGH SCORE!"
        56 45 20 41 43 48
        49 45 56 45 44 20
        41 20 48 49 47 48
        20 53 43 4F 52 45
        21
   6EAB 00                  385 	.db 0x00
   6EAC                     386 __str_74:
   6EAC 45 4E 54 45 52 20   387 	.ascii "ENTER YOUR INITIALS:"
        59 4F 55 52 20 49
        4E 49 54 49 41 4C
        53 3A
   6EC0 00                  388 	.db 0x00
   6EC1                     389 __str_75:
   6EC1 2A 2A 2A            390 	.ascii "***"
   6EC4 00                  391 	.db 0x00
   6EC5                     392 __str_76:
   6EC5 20 20 57 45 4C 4C   393 	.ascii "  WELL DONE,"
        20 44 4F 4E 45 2C
   6ED1 00                  394 	.db 0x00
   6ED2                     395 __str_77:
   6ED2 20 20 20 43 41 50   396 	.ascii "   CAPTAIN!"
        54 41 49 4E 21
   6EDD 00                  397 	.db 0x00
   6EDE                     398 __str_78:
   6EDE 20 20 54 48 45 20   399 	.ascii "  THE ALIENS "
        41 4C 49 45 4E 53
        20
   6EEB 00                  400 	.db 0x00
   6EEC                     401 __str_79:
   6EEC 20 20 41 4E 44 20   402 	.ascii "  AND THEIR"
        54 48 45 49 52
   6EF7 00                  403 	.db 0x00
   6EF8                     404 __str_80:
   6EF8 20 20 53 50 41 57   405 	.ascii "  SPAWN ARE"
        4E 20 41 52 45
   6F03 00                  406 	.db 0x00
   6F04                     407 __str_81:
   6F04 20 20 20 44 45 46   408 	.ascii "   DEFEATED!"
        45 41 54 45 44 21
   6F10 00                  409 	.db 0x00
   6F11                     410 __str_82:
   6F11 20 20 42 55 54 20   411 	.ascii "  BUT THEY"
        54 48 45 59
   6F1B 00                  412 	.db 0x00
   6F1C                     413 __str_83:
   6F1C 57 49 4C 4C 20 42   414 	.ascii "WILL BE BACK!"
        45 20 42 41 43 4B
        21
   6F29 00                  415 	.db 0x00
   6F2A                     416 __str_84:
   6F2A 20 20 43 4F 4E 54   417 	.ascii "  CONTINUE?"
        49 4E 55 45 3F
   6F35 00                  418 	.db 0x00
   6F36                     419 __str_85:
   6F36 20 20 20 20 28 59   420 	.ascii "    (Y/N)"
        2F 4E 29
   6F3F 00                  421 	.db 0x00
                            422 	.area _INITIALIZER
                            423 	.area _CABS (ABS)
