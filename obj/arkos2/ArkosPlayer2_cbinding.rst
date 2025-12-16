ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 1.
Hexadecimal [16-Bits]



                              1 ;;-----------------------------LICENSE NOTICE------------------------------------
                              2 ;;  ArkosTracker 2 for CPCTelera
                              3 ;;  Copyright (C) 2020 Arnaud Bouche (@Arnaud6128)
                              4 ;;
                              5 ;;  This program is free software: you can redistribute it and/or modify
                              6 ;;  it under the terms of the GNU Lesser General Public License as published by
                              7 ;;  the Free Software Foundation, either version 3 of the License, or
                              8 ;;  (at your option) any later version.
                              9 ;;
                             10 ;;  This program is distributed in the hope that it will be useful,
                             11 ;;  but WITHOUT ANY WARRANTY; without even the implied warranty of
                             12 ;;  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
                             13 ;;  GNU Lesser General Public License for more details.
                             14 ;;
                             15 ;;  You should have received a copy of the GNU Lesser General Public License
                             16 ;;  along with this program.  If not, see <http://www.gnu.org/licenses/>.
                             17 ;;-------------------------------------------------------------------------------
                             18 
                             19 .module arkos2
                             20 
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 2.
Hexadecimal [16-Bits]



                             21 .include "at2_files.asm"
                     0001     1 PLY_AKM_REGISTERS_OFFSETVOLUME = .+1
                     0001     2 PLY_AKM_DATA_OFFSETTRANSPOSITION = .+1
                     0001     3 PLY_AKM_OFFSET1B = .+1
                     0001     4 PLY_AKM_STOP_SOUNDS = .+1
                     0001     5 PLY_AKM_USE_HOOKS = .+1
   8072                       6 AHARMLESSGRENADE_START:
   8072                       7 _AHARMLESSGRENADE_START::
   8072 7A 80                 8 PLY_AKM_DATA_OFFSETWAITEMPTYCELL: .dw AHARMLESSGRENADE_INSTRUMENTINDEXES
                     0003     9 PLY_AKM_SOUNDEFFECTDATA_OFFSETCURRENTSTEP = .+1
   8074                      10 PLY_AKM_SOUNDEFFECTDATA_OFFSETINVERTEDVOLUME:
   8074                      11 PLY_AKM_OFFSET2B:
   8074 93 81                12 PLY_AKM_DATA_OFFSETPTSTARTTRACK: .dw AHARMLESSGRENADE_ARPEGGIOINDEXES-2
                     0005    13 PLY_AKM_REGISTERS_OFFSETSOFTWAREPERIODLSB = .+1
   8076                      14 PLY_AKM_SOUNDEFFECTDATA_OFFSETSPEED:
   8076 A7 81                15 PLY_AKM_DATA_OFFSETPTTRACK: .dw AHARMLESSGRENADE_PITCHINDEXES-2
                     0007    16 PLY_AKM_DATA_OFFSETESCAPENOTE = .+1
   8078 B3 81                17 PLY_AKM_DATA_OFFSETBASENOTE: .dw AHARMLESSGRENADE_SUBSONG0
                     0009    18 PLY_AKM_DATA_OFFSETESCAPEWAIT = .+1
                     0009    19 PLY_AKM_DATA_OFFSETSECONDARYINSTRUMENT = .+1
                     0009    20 PLY_AKM_REGISTERS_OFFSETSOFTWAREPERIODMSB = .+1
   807A                      21 AHARMLESSGRENADE_INSTRUMENTINDEXES:
   807A                      22 PLY_AKM_CHANNEL_SOUNDEFFECTDATASIZE:
   807A A2 80                23 PLY_AKM_DATA_OFFSETESCAPEINSTRUMENT: .dw AHARMLESSGRENADE_INSTRUMENT0
   807C A7 80                24 PLY_AKM_DATA_OFFSETPTINSTRUMENT: .dw AHARMLESSGRENADE_INSTRUMENT1
                     000D    25 PLY_AKM_DATA_OFFSETINSTRUMENTSPEED = .+1
   807E B9 80                26 PLY_AKM_DATA_OFFSETINSTRUMENTCURRENTSTEP: .dw AHARMLESSGRENADE_INSTRUMENT2
                     000F    27 PLY_AKM_DATA_OFFSETISPITCHUPDOWNUSED = .+1
   8080 D7 80                28 PLY_AKM_DATA_OFFSETTRACKINVERTEDVOLUME: .dw AHARMLESSGRENADE_INSTRUMENT3
   8082 E1 80                29 PLY_AKM_DATA_OFFSETTRACKPITCHINTEGER: .dw AHARMLESSGRENADE_INSTRUMENT4
                     0013    30 PLY_AKM_DATA_OFFSETTRACKPITCHSPEED = .+1
   8084 E9 80                31 PLY_AKM_DATA_OFFSETTRACKPITCHDECIMAL: .dw AHARMLESSGRENADE_INSTRUMENT5
                     0015    32 PLY_AKM_DATA_OFFSETISARPEGGIOTABLEUSED = .+1
   8086 F3 80                33     .dw AHARMLESSGRENADE_INSTRUMENT6
   8088 F9 80                34 PLY_AKM_DATA_OFFSETPTARPEGGIOTABLE: .dw AHARMLESSGRENADE_INSTRUMENT7
                     0019    35 PLY_AKM_DATA_OFFSETARPEGGIOCURRENTSTEP = .+1
   808A 0B 81                36 PLY_AKM_DATA_OFFSETPTARPEGGIOOFFSET: .dw AHARMLESSGRENADE_INSTRUMENT8
                     001B    37 PLY_AKM_DATA_OFFSETCURRENTARPEGGIOVALUE = .+1
   808C 10 81                38 PLY_AKM_DATA_OFFSETARPEGGIOORIGINALSPEED: .dw AHARMLESSGRENADE_INSTRUMENT9
                     001D    39 PLY_AKM_DATA_OFFSETPTPITCHTABLE = .+1
   808E 29 81                40 PLY_AKM_DATA_OFFSETISPITCHTABLEUSED: .dw AHARMLESSGRENADE_INSTRUMENT10
                     001F    41 PLY_AKM_DATA_OFFSETPTPITCHOFFSET = .+1
   8090 2E 81                42     .dw AHARMLESSGRENADE_INSTRUMENT11
                     0021    43 PLY_AKM_DATA_OFFSETPITCHORIGINALSPEED = .+1
   8092 37 81                44 PLY_AKM_DATA_OFFSETPITCHCURRENTSTEP: .dw AHARMLESSGRENADE_INSTRUMENT12
   8094 3C 81                45 PLY_AKM_DATA_OFFSETCURRENTPITCHTABLEVALUE: .dw AHARMLESSGRENADE_INSTRUMENT13
   8096 41 81                46 PLY_AKM_TRACK1_DATA_SIZE: .dw AHARMLESSGRENADE_INSTRUMENT14
   8098 46 81                47     .dw AHARMLESSGRENADE_INSTRUMENT15
   809A 5D 81                48     .dw AHARMLESSGRENADE_INSTRUMENT16
   809C 6B 81                49     .dw AHARMLESSGRENADE_INSTRUMENT17
   809E 79 81                50     .dw AHARMLESSGRENADE_INSTRUMENT18
   80A0 87 81                51     .dw AHARMLESSGRENADE_INSTRUMENT19
   80A2 FF                   52 AHARMLESSGRENADE_INSTRUMENT0: .db 255
   80A3 00                   53 AHARMLESSGRENADE_INSTRUMENT0LOOP: .db 0
   80A4 04                   54     .db 4
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 3.
Hexadecimal [16-Bits]



   80A5 A3 80                55     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80A7 01                   56 AHARMLESSGRENADE_INSTRUMENT1: .db 1
   80A8 D2                   57     .db 210
   80A9 0C                   58     .db 12
   80AA B2                   59     .db 178
   80AB 0C                   60     .db 12
   80AC B2                   61     .db 178
   80AD 0C                   62     .db 12
   80AE 52                   63     .db 82
   80AF A9                   64     .db 169
   80B0 18                   65     .db 24
   80B1 29                   66     .db 41
   80B2 A9                   67     .db 169
   80B3 18                   68     .db 24
   80B4 25                   69     .db 37
   80B5 21                   70     .db 33
   80B6 04                   71     .db 4
   80B7 A3 80                72     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80B9 00                   73 AHARMLESSGRENADE_INSTRUMENT2: .db 0
   80BA BD                   74     .db 189
   80BB 01                   75     .db 1
   80BC 02                   76     .db 2
   80BD FD                   77     .db 253
   80BE 01                   78     .db 1
   80BF 01                   79     .db 1
   80C0 20                   80     .db 32
   80C1 00                   81     .db 0
   80C2 7D                   82     .db 125
   80C3 30                   83     .db 48
   80C4 00                   84     .db 0
   80C5 7D                   85     .db 125
   80C6 44                   86     .db 68
   80C7 00                   87     .db 0
   80C8 7D                   88     .db 125
   80C9 74                   89     .db 116
   80CA 00                   90     .db 0
   80CB 7D                   91     .db 125
   80CC E4                   92     .db 228
   80CD 00                   93     .db 0
   80CE 79                   94     .db 121
   80CF B4                   95     .db 180
   80D0 00                   96     .db 0
   80D1 75                   97     .db 117
   80D2 24                   98     .db 36
   80D3 01                   99     .db 1
   80D4 04                  100     .db 4
   80D5 A3 80               101     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80D7 00                  102 AHARMLESSGRENADE_INSTRUMENT3: .db 0
   80D8 F8                  103     .db 248
   80D9 01                  104     .db 1
   80DA D8                  105     .db 216
   80DB 01                  106     .db 1
   80DC B8                  107     .db 184
   80DD 01                  108     .db 1
   80DE 04                  109     .db 4
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 4.
Hexadecimal [16-Bits]



   80DF A3 80               110     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80E1 00                  111 AHARMLESSGRENADE_INSTRUMENT4: .db 0
   80E2 F8                  112     .db 248
   80E3 04                  113     .db 4
   80E4 C8                  114     .db 200
   80E5 01                  115     .db 1
   80E6 04                  116     .db 4
   80E7 A3 80               117     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80E9 00                  118 AHARMLESSGRENADE_INSTRUMENT5: .db 0
   80EA F8                  119 AHARMLESSGRENADE_INSTRUMENT5LOOP: .db 248
   80EB 01                  120     .db 1
   80EC C8                  121     .db 200
   80ED 01                  122     .db 1
   80EE B0                  123     .db 176
   80EF 01                  124     .db 1
   80F0 04                  125     .db 4
   80F1 EA 80               126     .dw AHARMLESSGRENADE_INSTRUMENT5LOOP
   80F3 03                  127 AHARMLESSGRENADE_INSTRUMENT6: .db 3
   80F4 F8                  128     .db 248
   80F5 01                  129     .db 1
   80F6 04                  130     .db 4
   80F7 A3 80               131     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   80F9 02                  132 AHARMLESSGRENADE_INSTRUMENT7: .db 2
   80FA 3D                  133     .db 61
   80FB 35                  134     .db 53
   80FC 31                  135     .db 49
   80FD 2D                  136     .db 45
   80FE 29                  137     .db 41
   80FF 25                  138     .db 37
   8100 21                  139     .db 33
   8101 1D                  140     .db 29
   8102 19                  141     .db 25
   8103 15                  142     .db 21
   8104 11                  143     .db 17
   8105 0D                  144     .db 13
   8106 09                  145     .db 9
   8107 05                  146     .db 5
   8108 04                  147     .db 4
   8109 A3 80               148     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   810B 00                  149 AHARMLESSGRENADE_INSTRUMENT8: .db 0
   810C 4A                  150 AHARMLESSGRENADE_INSTRUMENT8LOOP: .db 74
   810D 04                  151     .db 4
   810E 0C 81               152     .dw AHARMLESSGRENADE_INSTRUMENT8LOOP
   8110 00                  153 AHARMLESSGRENADE_INSTRUMENT9: .db 0
   8111 F8                  154     .db 248
   8112 02                  155     .db 2
   8113 39                  156     .db 57
   8114 F5                  157     .db 245
   8115 01                  158     .db 1
   8116 01                  159     .db 1
   8117 D0                  160     .db 208
   8118 00                  161     .db 0
   8119 ED                  162     .db 237
   811A 01                  163     .db 1
   811B 01                  164     .db 1
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 5.
Hexadecimal [16-Bits]



   811C 90                  165     .db 144
   811D 01                  166     .db 1
   811E D8                  167     .db 216
   811F 01                  168     .db 1
   8120 D8                  169     .db 216
   8121 03                  170     .db 3
   8122 D0                  171     .db 208
   8123 04                  172     .db 4
   8124 C8                  173     .db 200
   8125 01                  174     .db 1
   8126 04                  175     .db 4
   8127 A3 80               176     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   8129 04                  177 AHARMLESSGRENADE_INSTRUMENT10: .db 4
   812A 52                  178 AHARMLESSGRENADE_INSTRUMENT10LOOP: .db 82
   812B 04                  179     .db 4
   812C 2A 81               180     .dw AHARMLESSGRENADE_INSTRUMENT10LOOP
   812E 01                  181 AHARMLESSGRENADE_INSTRUMENT11: .db 1
   812F C2                  182 AHARMLESSGRENADE_INSTRUMENT11LOOP: .db 194
   8130 0C                  183     .db 12
   8131 C2                  184     .db 194
   8132 0C                  185     .db 12
   8133 78                  186     .db 120
   8134 04                  187     .db 4
   8135 2F 81               188     .dw AHARMLESSGRENADE_INSTRUMENT11LOOP
   8137 00                  189 AHARMLESSGRENADE_INSTRUMENT12: .db 0
   8138 3D                  190 AHARMLESSGRENADE_INSTRUMENT12LOOP: .db 61
   8139 04                  191     .db 4
   813A 38 81               192     .dw AHARMLESSGRENADE_INSTRUMENT12LOOP
   813C 00                  193 AHARMLESSGRENADE_INSTRUMENT13: .db 0
   813D 3D                  194     .db 61
   813E 04                  195     .db 4
   813F A3 80               196     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   8141 00                  197 AHARMLESSGRENADE_INSTRUMENT14: .db 0
   8142 3A                  198 AHARMLESSGRENADE_INSTRUMENT14LOOP: .db 58
   8143 04                  199     .db 4
   8144 42 81               200     .dw AHARMLESSGRENADE_INSTRUMENT14LOOP
   8146 01                  201 AHARMLESSGRENADE_INSTRUMENT15: .db 1
   8147 3D                  202     .db 61
   8148 79                  203 AHARMLESSGRENADE_INSTRUMENT15LOOP: .db 121
   8149 FB                  204     .db 251
   814A FF                  205     .db 255
   814B 31                  206     .db 49
   814C 6D                  207     .db 109
   814D 05                  208     .db 5
   814E 00                  209     .db 0
   814F 3D                  210     .db 61
   8150 75                  211     .db 117
   8151 F9                  212     .db 249
   8152 FF                  213     .db 255
   8153 25                  214     .db 37
   8154 69                  215     .db 105
   8155 20                  216     .db 32
   8156 00                  217     .db 0
   8157 2D                  218     .db 45
   8158 31                  219     .db 49
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 6.
Hexadecimal [16-Bits]



   8159 39                  220     .db 57
   815A 04                  221     .db 4
   815B 48 81               222     .dw AHARMLESSGRENADE_INSTRUMENT15LOOP
   815D 00                  223 AHARMLESSGRENADE_INSTRUMENT16: .db 0
   815E E8                  224     .db 232
   815F 05                  225     .db 5
   8160 D8                  226     .db 216
   8161 05                  227     .db 5
   8162 D0                  228     .db 208
   8163 05                  229     .db 5
   8164 C8                  230     .db 200
   8165 05                  231     .db 5
   8166 B8                  232     .db 184
   8167 05                  233     .db 5
   8168 04                  234     .db 4
   8169 A3 80               235     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   816B 00                  236 AHARMLESSGRENADE_INSTRUMENT17: .db 0
   816C E8                  237     .db 232
   816D 09                  238     .db 9
   816E D8                  239     .db 216
   816F 09                  240     .db 9
   8170 D0                  241     .db 208
   8171 09                  242     .db 9
   8172 C8                  243     .db 200
   8173 09                  244     .db 9
   8174 B8                  245     .db 184
   8175 09                  246     .db 9
   8176 04                  247     .db 4
   8177 A3 80               248     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   8179 00                  249 AHARMLESSGRENADE_INSTRUMENT18: .db 0
   817A E8                  250     .db 232
   817B 11                  251     .db 17
   817C D8                  252     .db 216
   817D 11                  253     .db 17
   817E D0                  254     .db 208
   817F 11                  255     .db 17
   8180 C8                  256     .db 200
   8181 11                  257     .db 17
   8182 B8                  258     .db 184
   8183 11                  259     .db 17
   8184 04                  260     .db 4
   8185 A3 80               261     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
   8187 00                  262 AHARMLESSGRENADE_INSTRUMENT19: .db 0
   8188 E8                  263     .db 232
   8189 19                  264     .db 25
   818A D8                  265     .db 216
   818B 19                  266     .db 25
   818C D0                  267     .db 208
   818D 19                  268     .db 25
   818E C8                  269     .db 200
   818F 19                  270     .db 25
   8190 B8                  271     .db 184
   8191 19                  272     .db 25
   8192 04                  273     .db 4
   8193 A3 80               274     .dw AHARMLESSGRENADE_INSTRUMENT0LOOP
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 7.
Hexadecimal [16-Bits]



   8195 99 81               275 AHARMLESSGRENADE_ARPEGGIOINDEXES: .dw AHARMLESSGRENADE_ARPEGGIO1
   8197 A0 81               276     .dw AHARMLESSGRENADE_ARPEGGIO2
   8199 00                  277 AHARMLESSGRENADE_ARPEGGIO1: .db 0
   819A 00                  278     .db 0
   819B 18                  279     .db 24
   819C 12                  280     .db 18
   819D E8                  281     .db 232
   819E 24                  282     .db 36
   819F 01                  283     .db 1
   81A0 00                  284 AHARMLESSGRENADE_ARPEGGIO2: .db 0
   81A1 00                  285     .db 0
   81A2 0C                  286     .db 12
   81A3 FA                  287     .db 250
   81A4 E8                  288     .db 232
   81A5 F4                  289     .db 244
   81A6 00                  290     .db 0
   81A7 18                  291     .db 24
   81A8 01                  292     .db 1
   81A9 AB 81               293 AHARMLESSGRENADE_PITCHINDEXES: .dw AHARMLESSGRENADE_PITCH1
   81AB 01                  294 AHARMLESSGRENADE_PITCH1: .db 1
   81AC 00                  295     .db 0
   81AD 00                  296     .db 0
   81AE 00                  297     .db 0
   81AF FE                  298     .db 254
   81B0 F8                  299     .db 248
   81B1 04                  300     .db 4
   81B2 05                  301     .db 5
   81B3 79 84               302 AHARMLESSGRENADE_SUBSONG0: .dw AHARMLESSGRENADE_SUBSONG0_NOTEINDEXES
   81B5 31 82               303     .dw AHARMLESSGRENADE_SUBSONG0_TRACKINDEXES
   81B7 06                  304     .db 6
   81B8 01                  305     .db 1
   81B9 02                  306     .db 2
   81BA 00                  307     .db 0
   81BB 01                  308     .db 1
   81BC 15                  309     .db 21
   81BD 0A                  310     .db 10
   81BE 00                  311     .db 0
   81BF 0C                  312     .db 12
   81C0 FA                  313 AHARMLESSGRENADE_SUBSONG0_LOOP: .db 250
   81C1 1F                  314     .db 31
   81C2 84                  315     .db 132
   81C3 00                  316     .db 0
   81C4 80                  317     .db 128
   81C5 00                  318     .db 0
   81C6 80                  319     .db 128
   81C7 A0                  320     .db 160
   81C8 85                  321     .db 133
   81C9 85                  322     .db 133
   81CA 80                  323     .db 128
   81CB 00                  324     .db 0
   81CC 9A                  325     .db 154
   81CD 00                  326     .db 0
   81CE A8                  327     .db 168
   81CF 01                  328     .db 1
   81D0 09                  329     .db 9
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 8.
Hexadecimal [16-Bits]



   81D1 01                  330     .db 1
   81D2 27                  331     .db 39
   81D3 01                  332     .db 1
   81D4 13                  333     .db 19
   81D5 AA                  334     .db 170
   81D6 17                  335     .db 23
   81D7 88                  336     .db 136
   81D8 87                  337     .db 135
   81D9 89                  338     .db 137
   81DA AA                  339     .db 170
   81DB 07                  340     .db 7
   81DC 01                  341     .db 1
   81DD 8F                  342     .db 143
   81DE 01                  343     .db 1
   81DF 90                  344     .db 144
   81E0 01                  345     .db 1
   81E1 95                  346     .db 149
   81E2 AA                  347     .db 170
   81E3 17                  348     .db 23
   81E4 88                  349     .db 136
   81E5 87                  350     .db 135
   81E6 89                  351     .db 137
   81E7 AA                  352     .db 170
   81E8 07                  353     .db 7
   81E9 01                  354     .db 1
   81EA 90                  355     .db 144
   81EB 01                  356     .db 1
   81EC 97                  357     .db 151
   81ED 01                  358     .db 1
   81EE A7                  359     .db 167
   81EF AA                  360     .db 170
   81F0 17                  361     .db 23
   81F1 88                  362     .db 136
   81F2 87                  363     .db 135
   81F3 89                  364     .db 137
   81F4 AA                  365     .db 170
   81F5 07                  366     .db 7
   81F6 01                  367     .db 1
   81F7 75                  368     .db 117
   81F8 01                  369     .db 1
   81F9 76                  370     .db 118
   81FA 01                  371     .db 1
   81FB 7B                  372     .db 123
   81FC AA                  373     .db 170
   81FD 1F                  374     .db 31
   81FE 8A                  375     .db 138
   81FF 8B                  376     .db 139
   8200 01                  377     .db 1
   8201 BD                  378     .db 189
   8202 80                  379     .db 128
   8203 02                  380     .db 2
   8204 0A                  381     .db 10
   8205 82                  382     .db 130
   8206 1B                  383     .db 27
   8207 01                  384     .db 1
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 9.
Hexadecimal [16-Bits]



   8208 B6                  385     .db 182
   8209 AA                  386     .db 170
   820A 03                  387     .db 3
   820B 80                  388     .db 128
   820C 81                  389     .db 129
   820D 80                  390     .db 128
   820E AA                  391     .db 170
   820F 1F                  392     .db 31
   8210 01                  393     .db 1
   8211 C7                  394     .db 199
   8212 82                  395     .db 130
   8213 83                  396     .db 131
   8214 00                  397     .db 0
   8215 08                  398     .db 8
   8216 8C                  399     .db 140
   8217 00                  400     .db 0
   8218 46                  401     .db 70
   8219 0F                  402     .db 15
   821A 02                  403     .db 2
   821B 02                  404     .db 2
   821C FE                  405     .db 254
   821D 03                  406     .db 3
   821E 00                  407     .db 0
   821F 80                  408     .db 128
   8220 02                  409     .db 2
   8221 81                  410     .db 129
   8222 00                  411     .db 0
   8223 86                  412     .db 134
   8224 50                  413     .db 80
   8225 0A                  414     .db 10
   8226 04                  415     .db 4
   8227 50                  416     .db 80
   8228 14                  417     .db 20
   8229 08                  418     .db 8
   822A 50                  419     .db 80
   822B 24                  420     .db 36
   822C 0E                  421     .db 14
   822D 01                  422     .db 1
   822E 00                  423     .db 0
   822F C0 81               424     .dw AHARMLESSGRENADE_SUBSONG0_LOOP
   8231 3A 84               425 AHARMLESSGRENADE_SUBSONG0_TRACKINDEXES: .dw AHARMLESSGRENADE_SUBSONG0_TRACK22
   8233 3D 84               426     .dw AHARMLESSGRENADE_SUBSONG0_TRACK23
   8235 E4 83               427     .dw AHARMLESSGRENADE_SUBSONG0_TRACK19
   8237 23 84               428     .dw AHARMLESSGRENADE_SUBSONG0_TRACK21
   8239 4B 82               429     .dw AHARMLESSGRENADE_SUBSONG0_TRACK0
   823B 65 82               430     .dw AHARMLESSGRENADE_SUBSONG0_TRACK1
   823D 6F 84               431     .dw AHARMLESSGRENADE_SUBSONG0_TRACK25
   823F 4C 83               432     .dw AHARMLESSGRENADE_SUBSONG0_TRACK8
   8241 FD 82               433     .dw AHARMLESSGRENADE_SUBSONG0_TRACK6
   8243 23 83               434     .dw AHARMLESSGRENADE_SUBSONG0_TRACK7
   8245 A0 83               435     .dw AHARMLESSGRENADE_SUBSONG0_TRACK15
   8247 AB 83               436     .dw AHARMLESSGRENADE_SUBSONG0_TRACK16
   8249 44 84               437     .dw AHARMLESSGRENADE_SUBSONG0_TRACK24
   824B 92                  438 AHARMLESSGRENADE_SUBSONG0_TRACK0: .db 146
   824C 52                  439     .db 82
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 10.
Hexadecimal [16-Bits]



   824D 92                  440     .db 146
   824E 92                  441     .db 146
   824F 52                  442     .db 82
   8250 92                  443     .db 146
   8251 92                  444     .db 146
   8252 92                  445     .db 146
   8253 92                  446     .db 146
   8254 92                  447     .db 146
   8255 52                  448     .db 82
   8256 92                  449     .db 146
   8257 92                  450     .db 146
   8258 52                  451     .db 82
   8259 52                  452     .db 82
   825A 5A                  453     .db 90
   825B 5E                  454     .db 94
   825C 1D                  455     .db 29
   825D 5E                  456     .db 94
   825E 20                  457     .db 32
   825F 55                  458     .db 85
   8260 5E                  459     .db 94
   8261 1D                  460     .db 29
   8262 50                  461     .db 80
   8263 DA                  462     .db 218
   8264 7F                  463     .db 127
   8265 CD                  464 AHARMLESSGRENADE_SUBSONG0_TRACK1: .db 205
   8266 7F                  465     .db 127
   8267 0C                  466 AHARMLESSGRENADE_SUBSONG0_TRACK2: .db 12
   8268 60                  467     .db 96
   8269 00                  468     .db 0
   826A 0C                  469     .db 12
   826B 70                  470     .db 112
   826C 03                  471     .db 3
   826D 32                  472     .db 50
   826E 0C                  473     .db 12
   826F 40                  474     .db 64
   8270 02                  475     .db 2
   8271 0C                  476     .db 12
   8272 40                  477     .db 64
   8273 32                  478     .db 50
   8274 0C                  479     .db 12
   8275 60                  480     .db 96
   8276 02                  481     .db 2
   8277 0C                  482     .db 12
   8278 70                  483     .db 112
   8279 04                  484     .db 4
   827A 12                  485     .db 18
   827B 0C                  486     .db 12
   827C 70                  487     .db 112
   827D 03                  488     .db 3
   827E 22                  489     .db 34
   827F 0C                  490     .db 12
   8280 40                  491     .db 64
   8281 32                  492     .db 50
   8282 0C                  493     .db 12
   8283 60                  494     .db 96
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 11.
Hexadecimal [16-Bits]



   8284 02                  495     .db 2
   8285 0C                  496     .db 12
   8286 70                  497     .db 112
   8287 05                  498     .db 5
   8288 12                  499     .db 18
   8289 0C                  500     .db 12
   828A 70                  501     .db 112
   828B 03                  502     .db 3
   828C 22                  503     .db 34
   828D 0C                  504     .db 12
   828E 70                  505     .db 112
   828F 04                  506     .db 4
   8290 32                  507     .db 50
   8291 0C                  508     .db 12
   8292 60                  509     .db 96
   8293 02                  510     .db 2
   8294 0C                  511     .db 12
   8295 70                  512     .db 112
   8296 06                  513     .db 6
   8297 32                  514     .db 50
   8298 0C                  515     .db 12
   8299 70                  516     .db 112
   829A 04                  517     .db 4
   829B 52                  518     .db 82
   829C 0C                  519     .db 12
   829D 70                  520     .db 112
   829E 06                  521     .db 6
   829F 22                  522     .db 34
   82A0 0C                  523     .db 12
   82A1 60                  524     .db 96
   82A2 02                  525     .db 2
   82A3 0C                  526     .db 12
   82A4 70                  527     .db 112
   82A5 03                  528     .db 3
   82A6 22                  529     .db 34
   82A7 0C                  530     .db 12
   82A8 70                  531     .db 112
   82A9 04                  532     .db 4
   82AA 12                  533     .db 18
   82AB 0C                  534     .db 12
   82AC 70                  535     .db 112
   82AD 03                  536     .db 3
   82AE 32                  537     .db 50
   82AF 0C                  538     .db 12
   82B0 60                  539     .db 96
   82B1 02                  540     .db 2
   82B2 0C                  541     .db 12
   82B3 70                  542     .db 112
   82B4 04                  543     .db 4
   82B5 22                  544     .db 34
   82B6 0C                  545     .db 12
   82B7 70                  546     .db 112
   82B8 05                  547     .db 5
   82B9 32                  548     .db 50
   82BA 0C                  549     .db 12
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 12.
Hexadecimal [16-Bits]



   82BB 70                  550     .db 112
   82BC 04                  551     .db 4
   82BD 12                  552     .db 18
   82BE 0C                  553     .db 12
   82BF 60                  554     .db 96
   82C0 02                  555     .db 2
   82C1 0C                  556     .db 12
   82C2 70                  557     .db 112
   82C3 03                  558     .db 3
   82C4 12                  559     .db 18
   82C5 0C                  560     .db 12
   82C6 70                  561     .db 112
   82C7 05                  562     .db 5
   82C8 32                  563     .db 50
   82C9 0C                  564     .db 12
   82CA 40                  565     .db 64
   82CB 42                  566     .db 66
   82CC 0C                  567     .db 12
   82CD 60                  568     .db 96
   82CE 02                  569     .db 2
   82CF 0C                  570     .db 12
   82D0 70                  571     .db 112
   82D1 03                  572     .db 3
   82D2 42                  573     .db 66
   82D3 0C                  574     .db 12
   82D4 70                  575     .db 112
   82D5 04                  576     .db 4
   82D6 22                  577     .db 34
   82D7 F0                  578     .db 240
   82D8 06                  579     .db 6
   82D9 7F                  580     .db 127
   82DA 0C                  581 AHARMLESSGRENADE_SUBSONG0_TRACK3: .db 12
   82DB FE                  582     .db 254
   82DC 4F                  583     .db 79
   82DD 07                  584     .db 7
   82DE 07                  585     .db 7
   82DF 21                  586     .db 33
   82E0 18                  587     .db 24
   82E1 0E                  588     .db 14
   82E2 4D                  589     .db 77
   82E3 0E                  590     .db 14
   82E4 48                  591     .db 72
   82E5 CE                  592     .db 206
   82E6 4C                  593     .db 76
   82E7 7F                  594     .db 127
   82E8 0C                  595 AHARMLESSGRENADE_SUBSONG0_TRACK4: .db 12
   82E9 E0                  596     .db 224
   82EA 03                  597     .db 3
   82EB 00                  598     .db 0
   82EC 0C                  599     .db 12
   82ED FE                  600     .db 254
   82EE 4B                  601     .db 75
   82EF 07                  602     .db 7
   82F0 07                  603     .db 7
   82F1 23                  604     .db 35
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 13.
Hexadecimal [16-Bits]



   82F2 18                  605     .db 24
   82F3 0E                  606     .db 14
   82F4 47                  607     .db 71
   82F5 0E                  608     .db 14
   82F6 4D                  609     .db 77
   82F7 CE                  610     .db 206
   82F8 4F                  611     .db 79
   82F9 7F                  612     .db 127
   82FA F2                  613 AHARMLESSGRENADE_SUBSONG0_TRACK5: .db 242
   82FB 08                  614     .db 8
   82FC 7F                  615     .db 127
   82FD 0C                  616 AHARMLESSGRENADE_SUBSONG0_TRACK6: .db 12
   82FE 45                  617     .db 69
   82FF 00                  618     .db 0
   8300 9D                  619     .db 157
   8301 F4                  620     .db 244
   8302 00                  621     .db 0
   8303 20                  622     .db 32
   8304 45                  623     .db 69
   8305 9D                  624     .db 157
   8306 F4                  625     .db 244
   8307 00                  626     .db 0
   8308 20                  627     .db 32
   8309 45                  628     .db 69
   830A 5D                  629     .db 93
   830B F4                  630     .db 244
   830C 00                  631     .db 0
   830D 20                  632     .db 32
   830E F1                  633     .db 241
   830F 00                  634     .db 0
   8310 06                  635     .db 6
   8311 72                  636     .db 114
   8312 0A                  637     .db 10
   8313 45                  638     .db 69
   8314 9D                  639     .db 157
   8315 F4                  640     .db 244
   8316 00                  641     .db 0
   8317 20                  642     .db 32
   8318 45                  643     .db 69
   8319 9D                  644     .db 157
   831A F4                  645     .db 244
   831B 00                  646     .db 0
   831C 20                  647     .db 32
   831D 45                  648     .db 69
   831E DD                  649     .db 221
   831F 7F                  650     .db 127
   8320 F4                  651     .db 244
   8321 00                  652     .db 0
   8322 20                  653     .db 32
   8323 0C                  654 AHARMLESSGRENADE_SUBSONG0_TRACK7: .db 12
   8324 72                  655     .db 114
   8325 0C                  656     .db 12
   8326 00                  657     .db 0
   8327 9D                  658     .db 157
   8328 F4                  659     .db 244
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 14.
Hexadecimal [16-Bits]



   8329 00                  660     .db 0
   832A 20                  661     .db 32
   832B 42                  662     .db 66
   832C 9D                  663     .db 157
   832D F4                  664     .db 244
   832E 00                  665     .db 0
   832F 20                  666     .db 32
   8330 42                  667     .db 66
   8331 5D                  668     .db 93
   8332 F4                  669     .db 244
   8333 00                  670     .db 0
   8334 20                  671     .db 32
   8335 F1                  672     .db 241
   8336 00                  673     .db 0
   8337 06                  674     .db 6
   8338 72                  675     .db 114
   8339 0C                  676     .db 12
   833A 0C                  677     .db 12
   833B 42                  678     .db 66
   833C 02                  679     .db 2
   833D 9D                  680     .db 157
   833E F4                  681     .db 244
   833F 00                  682     .db 0
   8340 20                  683     .db 32
   8341 42                  684     .db 66
   8342 9D                  685     .db 157
   8343 F4                  686     .db 244
   8344 00                  687     .db 0
   8345 20                  688     .db 32
   8346 42                  689     .db 66
   8347 DD                  690     .db 221
   8348 7F                  691     .db 127
   8349 F4                  692     .db 244
   834A 00                  693     .db 0
   834B 20                  694     .db 32
   834C 0C                  695 AHARMLESSGRENADE_SUBSONG0_TRACK8: .db 12
   834D E0                  696     .db 224
   834E 02                  697     .db 2
   834F 00                  698     .db 0
   8350 20                  699     .db 32
   8351 A0                  700     .db 160
   8352 76                  701     .db 118
   8353 09                  702     .db 9
   8354 0C                  703     .db 12
   8355 46                  704     .db 70
   8356 12                  705     .db 18
   8357 0C                  706     .db 12
   8358 46                  707     .db 70
   8359 22                  708     .db 34
   835A 0C                  709     .db 12
   835B 46                  710     .db 70
   835C 32                  711     .db 50
   835D 0C                  712     .db 12
   835E 46                  713     .db 70
   835F 42                  714     .db 66
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 15.
Hexadecimal [16-Bits]



   8360 0C                  715     .db 12
   8361 46                  716     .db 70
   8362 52                  717     .db 82
   8363 0C                  718     .db 12
   8364 46                  719     .db 70
   8365 62                  720     .db 98
   8366 0C                  721     .db 12
   8367 60                  722     .db 96
   8368 02                  723     .db 2
   8369 20                  724     .db 32
   836A 20                  725     .db 32
   836B E0                  726     .db 224
   836C 7F                  727     .db 127
   836D 8F                  728 AHARMLESSGRENADE_SUBSONG0_TRACK9: .db 143
   836E CA                  729     .db 202
   836F 7F                  730     .db 127
   8370 F3                  731 AHARMLESSGRENADE_SUBSONG0_TRACK10: .db 243
   8371 09                  732     .db 9
   8372 03                  733     .db 3
   8373 A0                  734     .db 160
   8374 43                  735     .db 67
   8375 E0                  736     .db 224
   8376 7F                  737     .db 127
   8377 BF                  738 AHARMLESSGRENADE_SUBSONG0_TRACK11: .db 191
   8378 0C                  739     .db 12
   8379 CA                  740     .db 202
   837A 7F                  741     .db 127
   837B 8E                  742 AHARMLESSGRENADE_SUBSONG0_TRACK12: .db 142
   837C 13                  743     .db 19
   837D 9D                  744     .db 157
   837E F4                  745     .db 244
   837F 00                  746     .db 0
   8380 10                  747     .db 16
   8381 CE                  748     .db 206
   8382 10                  749     .db 16
   8383 7F                  750     .db 127
   8384 0C                  751 AHARMLESSGRENADE_SUBSONG0_TRACK13: .db 12
   8385 E0                  752     .db 224
   8386 03                  753     .db 3
   8387 00                  754     .db 0
   8388 60                  755     .db 96
   8389 0C                  756     .db 12
   838A 73                  757     .db 115
   838B 04                  758     .db 4
   838C 32                  759     .db 50
   838D 0C                  760     .db 12
   838E 73                  761     .db 115
   838F 06                  762     .db 6
   8390 12                  763     .db 18
   8391 0C                  764     .db 12
   8392 F3                  765     .db 243
   8393 03                  766     .db 3
   8394 7F                  767     .db 127
   8395 22                  768     .db 34
   8396 BE                  769 AHARMLESSGRENADE_SUBSONG0_TRACK14: .db 190
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 16.
Hexadecimal [16-Bits]



   8397 13                  770     .db 19
   8398 0C                  771     .db 12
   8399 9D                  772     .db 157
   839A F4                  773     .db 244
   839B 00                  774     .db 0
   839C 10                  775     .db 16
   839D CE                  776     .db 206
   839E 10                  777     .db 16
   839F 7F                  778     .db 127
   83A0 FE                  779 AHARMLESSGRENADE_SUBSONG0_TRACK15: .db 254
   83A1 27                  780     .db 39
   83A2 0E                  781     .db 14
   83A3 05                  782     .db 5
   83A4 C3                  783     .db 195
   83A5 09                  784     .db 9
   83A6 F7                  785     .db 247
   83A7 08                  786     .db 8
   83A8 05                  787     .db 5
   83A9 C4                  788     .db 196
   83AA 7F                  789     .db 127
   83AB E0                  790 AHARMLESSGRENADE_SUBSONG0_TRACK16: .db 224
   83AC 02                  791     .db 2
   83AD A0                  792     .db 160
   83AE 60                  793     .db 96
   83AF F3                  794     .db 243
   83B0 09                  795     .db 9
   83B1 03                  796     .db 3
   83B2 E0                  797     .db 224
   83B3 02                  798     .db 2
   83B4 20                  799     .db 32
   83B5 20                  800     .db 32
   83B6 A0                  801     .db 160
   83B7 60                  802     .db 96
   83B8 C3                  803     .db 195
   83B9 03                  804     .db 3
   83BA A0                  805     .db 160
   83BB 43                  806     .db 67
   83BC A0                  807     .db 160
   83BD E0                  808     .db 224
   83BE 7F                  809     .db 127
   83BF 0C                  810 AHARMLESSGRENADE_SUBSONG0_TRACK17: .db 12
   83C0 B1                  811     .db 177
   83C1 0D                  812     .db 13
   83C2 40                  813     .db 64
   83C3 88                  814     .db 136
   83C4 8E                  815     .db 142
   83C5 37                  816     .db 55
   83C6 8B                  817     .db 139
   83C7 89                  818     .db 137
   83C8 0C                  819     .db 12
   83C9 81                  820     .db 129
   83CA 32                  821     .db 50
   83CB 81                  822     .db 129
   83CC 88                  823     .db 136
   83CD 8E                  824     .db 142
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 17.
Hexadecimal [16-Bits]



   83CE 36                  825     .db 54
   83CF 8B                  826     .db 139
   83D0 0C                  827     .db 12
   83D1 89                  828     .db 137
   83D2 22                  829     .db 34
   83D3 81                  830     .db 129
   83D4 81                  831     .db 129
   83D5 88                  832     .db 136
   83D6 8F                  833     .db 143
   83D7 C9                  834     .db 201
   83D8 7F                  835     .db 127
   83D9 F4                  836 AHARMLESSGRENADE_SUBSONG0_TRACK18: .db 244
   83DA 0B                  837     .db 11
   83DB 05                  838     .db 5
   83DC C0                  839     .db 192
   83DD 09                  840     .db 9
   83DE CE                  841     .db 206
   83DF 12                  842     .db 18
   83E0 05                  843     .db 5
   83E1 CE                  844     .db 206
   83E2 0F                  845     .db 15
   83E3 7F                  846     .db 127
   83E4 60                  847 AHARMLESSGRENADE_SUBSONG0_TRACK19: .db 96
   83E5 71                  848     .db 113
   83E6 10                  849     .db 16
   83E7 41                  850     .db 65
   83E8 60                  851     .db 96
   83E9 41                  852     .db 65
   83EA 60                  853     .db 96
   83EB 73                  854     .db 115
   83EC 09                  855     .db 9
   83ED 71                  856     .db 113
   83EE 10                  857     .db 16
   83EF 41                  858     .db 65
   83F0 41                  859     .db 65
   83F1 60                  860     .db 96
   83F2 71                  861     .db 113
   83F3 11                  862     .db 17
   83F4 41                  863     .db 65
   83F5 60                  864     .db 96
   83F6 41                  865     .db 65
   83F7 41                  866     .db 65
   83F8 60                  867     .db 96
   83F9 41                  868     .db 65
   83FA 71                  869     .db 113
   83FB 12                  870     .db 18
   83FC 60                  871     .db 96
   83FD 41                  872     .db 65
   83FE 60                  873     .db 96
   83FF 73                  874     .db 115
   8400 09                  875     .db 9
   8401 71                  876     .db 113
   8402 12                  877     .db 18
   8403 71                  878     .db 113
   8404 13                  879     .db 19
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 18.
Hexadecimal [16-Bits]



   8405 41                  880     .db 65
   8406 60                  881     .db 96
   8407 41                  882     .db 65
   8408 73                  883     .db 115
   8409 09                  884     .db 9
   840A 60                  885     .db 96
   840B 71                  886     .db 113
   840C 13                  887     .db 19
   840D E0                  888     .db 224
   840E 7F                  889     .db 127
   840F 0C                  890 AHARMLESSGRENADE_SUBSONG0_TRACK20: .db 12
   8410 B1                  891     .db 177
   8411 0F                  892     .db 15
   8412 20                  893     .db 32
   8413 8D                  894     .db 141
   8414 8D                  895     .db 141
   8415 8D                  896     .db 141
   8416 8D                  897     .db 141
   8417 8D                  898     .db 141
   8418 8D                  899     .db 141
   8419 8D                  900     .db 141
   841A 8D                  901     .db 141
   841B 8D                  902     .db 141
   841C 8D                  903     .db 141
   841D 8D                  904     .db 141
   841E 8D                  905     .db 141
   841F 8D                  906     .db 141
   8420 8D                  907     .db 141
   8421 CD                  908     .db 205
   8422 7F                  909     .db 127
   8423 0C                  910 AHARMLESSGRENADE_SUBSONG0_TRACK21: .db 12
   8424 B1                  911     .db 177
   8425 07                  912     .db 7
   8426 21                  913     .db 33
   8427 16                  914     .db 22
   8428 88                  915     .db 136
   8429 8E                  916     .db 142
   842A 37                  917     .db 55
   842B 8B                  918     .db 139
   842C 89                  919     .db 137
   842D 81                  920     .db 129
   842E 81                  921     .db 129
   842F 88                  922     .db 136
   8430 8E                  923     .db 142
   8431 36                  924     .db 54
   8432 8B                  925     .db 139
   8433 89                  926     .db 137
   8434 81                  927     .db 129
   8435 81                  928     .db 129
   8436 88                  929     .db 136
   8437 8F                  930     .db 143
   8438 C9                  931     .db 201
   8439 7F                  932     .db 127
   843A F1                  933 AHARMLESSGRENADE_SUBSONG0_TRACK22: .db 241
   843B 00                  934     .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 19.
Hexadecimal [16-Bits]



   843C 7F                  935     .db 127
   843D 0C                  936 AHARMLESSGRENADE_SUBSONG0_TRACK23: .db 12
   843E CE                  937     .db 206
   843F 3C                  938     .db 60
   8440 7F                  939     .db 127
   8441 F4                  940     .db 244
   8442 00                  941     .db 0
   8443 50                  942     .db 80
   8444 0C                  943 AHARMLESSGRENADE_SUBSONG0_TRACK24: .db 12
   8445 54                  944     .db 84
   8446 00                  945     .db 0
   8447 54                  946     .db 84
   8448 5E                  947     .db 94
   8449 1C                  948     .db 28
   844A 5F                  949     .db 95
   844B 57                  950     .db 87
   844C 5E                  951     .db 94
   844D 1F                  952     .db 31
   844E 50                  953     .db 80
   844F 50                  954     .db 80
   8450 50                  955     .db 80
   8451 50                  956     .db 80
   8452 50                  957     .db 80
   8453 50                  958     .db 80
   8454 5E                  959     .db 94
   8455 1C                  960     .db 28
   8456 50                  961     .db 80
   8457 5E                  962     .db 94
   8458 1F                  963     .db 31
   8459 50                  964     .db 80
   845A 57                  965     .db 87
   845B 57                  966     .db 87
   845C 57                  967     .db 87
   845D 57                  968     .db 87
   845E 5E                  969     .db 94
   845F 20                  970     .db 32
   8460 5E                  971     .db 94
   8461 21                  972     .db 33
   8462 54                  973     .db 84
   8463 54                  974     .db 84
   8464 54                  975     .db 84
   8465 54                  976     .db 84
   8466 54                  977     .db 84
   8467 5A                  978     .db 90
   8468 5E                  979     .db 94
   8469 19                  980     .db 25
   846A 50                  981     .db 80
   846B 52                  982     .db 82
   846C DE                  983     .db 222
   846D 16                  984     .db 22
   846E 7F                  985     .db 127
   846F 0C                  986 AHARMLESSGRENADE_SUBSONG0_TRACK25: .db 12
   8470 FE                  987     .db 254
   8471 48                  988     .db 72
   8472 0C                  989     .db 12
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 20.
Hexadecimal [16-Bits]



   8473 7F                  990     .db 127
   8474 51                  991     .db 81
   8475 F5                  992     .db 245
   8476 00                  993     .db 0
   8477 02                  994     .db 2
   8478 26                  995     .db 38
   8479 18                  996 AHARMLESSGRENADE_SUBSONG0_NOTEINDEXES: .db 24
   847A 30                  997     .db 48
   847B 17                  998     .db 23
   847C 24                  999     .db 36
   847D 1B                 1000     .db 27
   847E 23                 1001     .db 35
   847F 28                 1002     .db 40
   8480 1E                 1003     .db 30
   8481 33                 1004     .db 51
   8482 39                 1005     .db 57
   8483 1A                 1006     .db 26
   8484 3A                 1007     .db 58
   8485                    1008 SOUNDEFFECTS_SOUNDEFFECTS:
   8485 8F 84              1009 _SOUNDEFFECTS_SOUNDEFFECTS:: .dw SOUNDEFFECTS_SOUNDEFFECTS_SOUND1
   8487 A1 84              1010     .dw SOUNDEFFECTS_SOUNDEFFECTS_SOUND2
   8489 C7 84              1011     .dw SOUNDEFFECTS_SOUNDEFFECTS_SOUND3
   848B 06 85              1012     .dw SOUNDEFFECTS_SOUNDEFFECTS_SOUND4
   848D 1C 85              1013     .dw SOUNDEFFECTS_SOUNDEFFECTS_SOUND5
   848F 00                 1014 SOUNDEFFECTS_SOUNDEFFECTS_SOUND1: .db 0
   8490 BD                 1015 SOUNDEFFECTS_SOUNDEFFECTS_SOUND1_LOOP: .db 189
   8491 01                 1016     .db 1
   8492 5F                 1017     .db 95
   8493 00                 1018     .db 0
   8494 BD                 1019     .db 189
   8495 01                 1020     .db 1
   8496 63                 1021     .db 99
   8497 00                 1022     .db 0
   8498 B1                 1023     .db 177
   8499 01                 1024     .db 1
   849A 66                 1025     .db 102
   849B 00                 1026     .db 0
   849C AD                 1027     .db 173
   849D 01                 1028     .db 1
   849E 6A                 1029     .db 106
   849F 00                 1030     .db 0
   84A0 04                 1031     .db 4
   84A1 01                 1032 SOUNDEFFECTS_SOUNDEFFECTS_SOUND2: .db 1
   84A2 BD                 1033 SOUNDEFFECTS_SOUNDEFFECTS_SOUND2_LOOP: .db 189
   84A3 01                 1034     .db 1
   84A4 2D                 1035     .db 45
   84A5 01                 1036     .db 1
   84A6 BD                 1037     .db 189
   84A7 08                 1038     .db 8
   84A8 3F                 1039     .db 63
   84A9 01                 1040     .db 1
   84AA B9                 1041     .db 185
   84AB 02                 1042     .db 2
   84AC 92                 1043     .db 146
   84AD 01                 1044     .db 1
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 21.
Hexadecimal [16-Bits]



   84AE B5                 1045     .db 181
   84AF 10                 1046     .db 16
   84B0 D5                 1047     .db 213
   84B1 00                 1048     .db 0
   84B2 B1                 1049     .db 177
   84B3 02                 1050     .db 2
   84B4 E1                 1051     .db 225
   84B5 00                 1052     .db 0
   84B6 AD                 1053     .db 173
   84B7 02                 1054     .db 2
   84B8 EF                 1055     .db 239
   84B9 00                 1056     .db 0
   84BA A5                 1057     .db 165
   84BB 10                 1058     .db 16
   84BC 66                 1059     .db 102
   84BD 01                 1060     .db 1
   84BE 9D                 1061     .db 157
   84BF 1F                 1062     .db 31
   84C0 77                 1063     .db 119
   84C1 00                 1064     .db 0
   84C2 99                 1065     .db 153
   84C3 07                 1066     .db 7
   84C4 50                 1067     .db 80
   84C5 00                 1068     .db 0
   84C6 04                 1069     .db 4
   84C7 01                 1070 SOUNDEFFECTS_SOUNDEFFECTS_SOUND3: .db 1
   84C8 BD                 1071 SOUNDEFFECTS_SOUNDEFFECTS_SOUND3_LOOP: .db 189
   84C9 01                 1072     .db 1
   84CA 77                 1073     .db 119
   84CB 00                 1074     .db 0
   84CC 39                 1075     .db 57
   84CD 3C                 1076     .db 60
   84CE 00                 1077     .db 0
   84CF B5                 1078     .db 181
   84D0 01                 1079     .db 1
   84D1 5F                 1080     .db 95
   84D2 00                 1081     .db 0
   84D3 31                 1082     .db 49
   84D4 2F                 1083     .db 47
   84D5 00                 1084     .db 0
   84D6 B9                 1085     .db 185
   84D7 01                 1086     .db 1
   84D8 50                 1087     .db 80
   84D9 00                 1088     .db 0
   84DA 3D                 1089     .db 61
   84DB 28                 1090     .db 40
   84DC 00                 1091     .db 0
   84DD 03                 1092     .db 3
   84DE 0F                 1093     .db 15
   84DF 00                 1094     .db 0
   84E0 DE                 1095     .db 222
   84E1 01                 1096     .db 1
   84E2 3D                 1097     .db 61
   84E3 EF                 1098     .db 239
   84E4 00                 1099     .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 22.
Hexadecimal [16-Bits]



   84E5 03                 1100     .db 3
   84E6 0F                 1101     .db 15
   84E7 00                 1102     .db 0
   84E8 DE                 1103     .db 222
   84E9 01                 1104     .db 1
   84EA 3D                 1105     .db 61
   84EB EF                 1106     .db 239
   84EC 00                 1107     .db 0
   84ED 03                 1108     .db 3
   84EE 0F                 1109     .db 15
   84EF 00                 1110     .db 0
   84F0 DE                 1111     .db 222
   84F1 01                 1112     .db 1
   84F2 3D                 1113     .db 61
   84F3 EF                 1114     .db 239
   84F4 00                 1115     .db 0
   84F5 03                 1116     .db 3
   84F6 1E                 1117     .db 30
   84F7 00                 1118     .db 0
   84F8 BC                 1119     .db 188
   84F9 03                 1120     .db 3
   84FA 3D                 1121     .db 61
   84FB EF                 1122     .db 239
   84FC 00                 1123     .db 0
   84FD 03                 1124     .db 3
   84FE 1E                 1125     .db 30
   84FF 00                 1126     .db 0
   8500 BC                 1127     .db 188
   8501 03                 1128     .db 3
   8502 3D                 1129     .db 61
   8503 EF                 1130     .db 239
   8504 00                 1131     .db 0
   8505 04                 1132     .db 4
   8506 01                 1133 SOUNDEFFECTS_SOUNDEFFECTS_SOUND4: .db 1
   8507 BD                 1134 SOUNDEFFECTS_SOUNDEFFECTS_SOUND4_LOOP: .db 189
   8508 01                 1135     .db 1
   8509 77                 1136     .db 119
   850A 00                 1137     .db 0
   850B 3D                 1138     .db 61
   850C 38                 1139     .db 56
   850D 00                 1140     .db 0
   850E BD                 1141     .db 189
   850F 01                 1142     .db 1
   8510 6A                 1143     .db 106
   8511 00                 1144     .db 0
   8512 3D                 1145     .db 61
   8513 35                 1146     .db 53
   8514 00                 1147     .db 0
   8515 3D                 1148     .db 61
   8516 64                 1149     .db 100
   8517 00                 1150     .db 0
   8518 3D                 1151     .db 61
   8519 32                 1152     .db 50
   851A 00                 1153     .db 0
   851B 04                 1154     .db 4
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 23.
Hexadecimal [16-Bits]



   851C 01                 1155 SOUNDEFFECTS_SOUNDEFFECTS_SOUND5: .db 1
   851D 03                 1156 SOUNDEFFECTS_SOUNDEFFECTS_SOUND5_LOOP: .db 3
   851E 02                 1157     .db 2
   851F 00                 1158     .db 0
   8520 1B                 1159     .db 27
   8521 00                 1160     .db 0
   8522 03                 1161     .db 3
   8523 03                 1162     .db 3
   8524 00                 1163     .db 0
   8525 2F                 1164     .db 47
   8526 00                 1165     .db 0
   8527 03                 1166     .db 3
   8528 02                 1167     .db 2
   8529 00                 1168     .db 0
   852A 1E                 1169     .db 30
   852B 00                 1170     .db 0
   852C 03                 1171     .db 3
   852D 05                 1172     .db 5
   852E 00                 1173     .db 0
   852F 4B                 1174     .db 75
   8530 00                 1175     .db 0
   8531 03                 1176     .db 3
   8532 03                 1177     .db 3
   8533 00                 1178     .db 0
   8534 2F                 1179     .db 47
   8535 00                 1180     .db 0
   8536 03                 1181     .db 3
   8537 07                 1182     .db 7
   8538 00                 1183     .db 0
   8539 77                 1184     .db 119
   853A 00                 1185     .db 0
   853B 03                 1186     .db 3
   853C 05                 1187     .db 5
   853D 00                 1188     .db 0
   853E 4B                 1189     .db 75
   853F 00                 1190     .db 0
   8540 03                 1191     .db 3
   8541 0C                 1192     .db 12
   8542 00                 1193     .db 0
   8543 BE                 1194     .db 190
   8544 00                 1195     .db 0
   8545 03                 1196     .db 3
   8546 07                 1197     .db 7
   8547 00                 1198     .db 0
   8548 77                 1199     .db 119
   8549 00                 1200     .db 0
   854A 03                 1201     .db 3
   854B 13                 1202     .db 19
   854C 00                 1203     .db 0
   854D 2D                 1204     .db 45
   854E 01                 1205     .db 1
   854F 03                 1206     .db 3
   8550 0C                 1207     .db 12
   8551 00                 1208     .db 0
   8552 BE                 1209     .db 190
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 24.
Hexadecimal [16-Bits]



   8553 00                 1210     .db 0
   8554 03                 1211     .db 3
   8555 22                 1212     .db 34
   8556 00                 1213     .db 0
   8557 18                 1214     .db 24
   8558 02                 1215     .db 2
   8559 03                 1216     .db 3
   855A 32                 1217     .db 50
   855B 00                 1218     .db 0
   855C 24                 1219     .db 36
   855D 03                 1220     .db 3
   855E 04                 1221     .db 4
   855F C3 6D 86      [10] 1222 PLY_AKM_START: jp PLY_AKM_INIT
   8562 C3 01 87      [10] 1223     jp PLY_AKM_PLAY
   8565 C3 EB 86      [10] 1224     jp PLY_AKM_INITVARS_END
   8568                    1225 _PLY_AKM_INITSOUNDEFFECTS::
   8568 22 6E 85      [16] 1226 PLY_AKM_INITSOUNDEFFECTS: ld (PLY_AKM_PTSOUNDEFFECTTABLE+1),hl
   856B C9            [10] 1227     ret 
   856C                    1228 _PLY_AKM_PLAYSOUNDEFFECT::
   856C 3D            [ 4] 1229 PLY_AKM_PLAYSOUNDEFFECT: dec a
   856D 21 00 00      [10] 1230 PLY_AKM_PTSOUNDEFFECTTABLE: ld hl,#0
   8570 5F            [ 4] 1231     ld e,a
   8571 16 00         [ 7] 1232     ld d,#0
   8573 19            [11] 1233     add hl,de
   8574 19            [11] 1234     add hl,de
   8575 5E            [ 7] 1235     ld e,(hl)
   8576 23            [ 6] 1236     inc hl
   8577 56            [ 7] 1237     ld d,(hl)
   8578 1A            [ 7] 1238     ld a,(de)
   8579 13            [ 6] 1239     inc de
   857A 08            [ 4] 1240     ex af,af'
   857B 78            [ 4] 1241     ld a,b
   857C 21 55 86      [10] 1242     ld hl,#PLY_AKM_CHANNEL1_SOUNDEFFECTDATA
   857F 06 00         [ 7] 1243     ld b,#0
   8581 CB 21         [ 8] 1244     sla c
   8583 CB 21         [ 8] 1245     sla c
   8585 CB 21         [ 8] 1246     sla c
   8587 09            [11] 1247     add hl,bc
   8588 73            [ 7] 1248     ld (hl),e
   8589 23            [ 6] 1249     inc hl
   858A 72            [ 7] 1250     ld (hl),d
   858B 23            [ 6] 1251     inc hl
   858C 77            [ 7] 1252     ld (hl),a
   858D 23            [ 6] 1253     inc hl
   858E 36 00         [10] 1254     ld (hl),#0
   8590 23            [ 6] 1255     inc hl
   8591 08            [ 4] 1256     ex af,af'
   8592 77            [ 7] 1257     ld (hl),a
   8593 C9            [10] 1258     ret 
   8594                    1259 _PLY_AKM_STOPSOUNDEFFECTFROMCHANNEL::
   8594 87            [ 4] 1260 PLY_AKM_STOPSOUNDEFFECTFROMCHANNEL: add a,a
   8595 87            [ 4] 1261     add a,a
   8596 87            [ 4] 1262     add a,a
   8597 5F            [ 4] 1263     ld e,a
   8598 16 00         [ 7] 1264     ld d,#0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 25.
Hexadecimal [16-Bits]



   859A 21 55 86      [10] 1265     ld hl,#PLY_AKM_CHANNEL1_SOUNDEFFECTDATA
   859D 19            [11] 1266     add hl,de
   859E 72            [ 7] 1267     ld (hl),d
   859F 23            [ 6] 1268     inc hl
   85A0 72            [ 7] 1269     ld (hl),d
   85A1 C9            [10] 1270     ret 
   85A2 17            [ 4] 1271 PLY_AKM_PLAYSOUNDEFFECTSSTREAM: rla 
   85A3 17            [ 4] 1272     rla 
   85A4 DD 21 55 86   [14] 1273     ld ix,#PLY_AKM_CHANNEL1_SOUNDEFFECTDATA
   85A8 FD 21 18 8C   [14] 1274     ld iy,#PLY_AKM_TRACK3_DATA_END
   85AC 4F            [ 4] 1275     ld c,a
   85AD CD CF 85      [17] 1276     call PLY_AKM_PSES_PLAY
   85B0 DD 21 5D 86   [14] 1277     ld ix,#PLY_AKM_CHANNEL2_SOUNDEFFECTDATA
   85B4 FD 21 24 8C   [14] 1278     ld iy,#PLY_AKM_TRACK2_REGISTERS
   85B8 CB 39         [ 8] 1279     srl c
   85BA CD CF 85      [17] 1280     call PLY_AKM_PSES_PLAY
   85BD DD 21 65 86   [14] 1281     ld ix,#PLY_AKM_CHANNEL3_SOUNDEFFECTDATA
   85C1 FD 21 30 8C   [14] 1282     ld iy,#PLY_AKM_TRACK3_REGISTERS
   85C5 CB 19         [ 8] 1283     rr c
   85C7 CD CF 85      [17] 1284     call PLY_AKM_PSES_PLAY
   85CA 79            [ 4] 1285     ld a,c
   85CB 32 41 8C      [13] 1286     ld (PLY_AKM_MIXERREGISTER),a
   85CE C9            [10] 1287     ret 
   85CF DD 6E 00      [19] 1288 PLY_AKM_PSES_PLAY: ld l,+0(ix)
   85D2 DD 66 01      [19] 1289     ld h,+1(ix)
   85D5 7D            [ 4] 1290     ld a,l
   85D6 B4            [ 4] 1291     or h
   85D7 C8            [11] 1292     ret z
   85D8 7E            [ 7] 1293 PLY_AKM_PSES_READFIRSTBYTE: ld a,(hl)
   85D9 23            [ 6] 1294     inc hl
   85DA 47            [ 4] 1295     ld b,a
   85DB 1F            [ 4] 1296     rra 
   85DC 38 21         [12] 1297     jr c,PLY_AKM_PSES_SOFTWAREORSOFTWAREANDHARDWARE
   85DE 1F            [ 4] 1298     rra 
   85DF 1F            [ 4] 1299     rra 
   85E0 AF            [ 4] 1300 PLY_AKM_PSES_S_ENDORLOOP: xor a
   85E1 DD 77 00      [19] 1301     ld +0(ix),a
   85E4 DD 77 01      [19] 1302     ld +1(ix),a
   85E7 C9            [10] 1303     ret 
   85E8 DD 7E 03      [19] 1304 PLY_AKM_PSES_SAVEPOINTERANDEXIT: ld a,+3(ix)
   85EB DD BE 04      [19] 1305     cp +4(ix)
   85EE 38 0B         [12] 1306     jr c,PLY_AKM_PSES_NOTREACHED
   85F0 DD 36 03 00   [19] 1307     ld +3(ix),#0
   85F4 DD                 1308     .db 221
   85F5 75                 1309     .db 117
   85F6 00                 1310     .db +0
   85F7 DD                 1311     .db 221
   85F8 74                 1312     .db 116
   85F9 01                 1313     .db +1
   85FA C9            [10] 1314     ret 
   85FB DD 34 03      [23] 1315 PLY_AKM_PSES_NOTREACHED: inc +3(ix)
   85FE C9            [10] 1316     ret 
   85FF 1F            [ 4] 1317 PLY_AKM_PSES_SOFTWAREORSOFTWAREANDHARDWARE: rra 
   8600 38 0F         [12] 1318     jr c,PLY_AKM_PSES_SOFTWAREANDHARDWARE
   8602 CD 49 86      [17] 1319     call PLY_AKM_PSES_MANAGEVOLUMEFROMA_FILTER4BITS
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 26.
Hexadecimal [16-Bits]



   8605 CB 10         [ 8] 1320     rl b
   8607 DC 2B 86      [17] 1321     call c,PLY_AKM_PSES_READNOISEANDOPENNOISECHANNEL
   860A CB 91         [ 8] 1322     res 2,c
   860C CD 3E 86      [17] 1323     call PLY_AKM_PSES_READSOFTWAREPERIOD
   860F 18 D7         [12] 1324     jr PLY_AKM_PSES_SAVEPOINTERANDEXIT
   8611 CD 1B 86      [17] 1325 PLY_AKM_PSES_SOFTWAREANDHARDWARE: call PLY_AKM_PSES_SHARED_READRETRIGHARDWAREENVPERIODNOISE
   8614 CD 3E 86      [17] 1326     call PLY_AKM_PSES_READSOFTWAREPERIOD
   8617 CB 91         [ 8] 1327     res 2,c
   8619 18 CD         [12] 1328     jr PLY_AKM_PSES_SAVEPOINTERANDEXIT
   861B 1F            [ 4] 1329 PLY_AKM_PSES_SHARED_READRETRIGHARDWAREENVPERIODNOISE: rra 
   861C E6 07         [ 7] 1330     and #7
   861E C6 08         [ 7] 1331     add a,#8
   8620 32 F6 87      [13] 1332     ld (PLY_AKM_SENDPSGREGISTERR13+1),a
   8623 CD 33 86      [17] 1333     call PLY_AKM_PSES_READHARDWAREPERIOD
   8626 3E 10         [ 7] 1334     ld a,#16
   8628 C3 4B 86      [10] 1335     jp PLY_AKM_PSES_MANAGEVOLUMEFROMA_HARD
   862B 7E            [ 7] 1336 PLY_AKM_PSES_READNOISEANDOPENNOISECHANNEL: ld a,(hl)
   862C 32 3D 8C      [13] 1337     ld (PLY_AKM_NOISEREGISTER),a
   862F 23            [ 6] 1338     inc hl
   8630 CB A9         [ 8] 1339     res 5,c
   8632 C9            [10] 1340     ret 
   8633 7E            [ 7] 1341 PLY_AKM_PSES_READHARDWAREPERIOD: ld a,(hl)
   8634 32 45 8C      [13] 1342     ld (PLY_AKM_REG11),a
   8637 23            [ 6] 1343     inc hl
   8638 7E            [ 7] 1344     ld a,(hl)
   8639 32 49 8C      [13] 1345     ld (PLY_AKM_REG12),a
   863C 23            [ 6] 1346     inc hl
   863D C9            [10] 1347     ret 
   863E 7E            [ 7] 1348 PLY_AKM_PSES_READSOFTWAREPERIOD: ld a,(hl)
   863F FD 77 05      [19] 1349     ld +5(iy),a
   8642 23            [ 6] 1350     inc hl
   8643 7E            [ 7] 1351     ld a,(hl)
   8644 FD 77 09      [19] 1352     ld +9(iy),a
   8647 23            [ 6] 1353     inc hl
   8648 C9            [10] 1354     ret 
   8649 E6 0F         [ 7] 1355 PLY_AKM_PSES_MANAGEVOLUMEFROMA_FILTER4BITS: and #15
   864B DD 96 02      [19] 1356 PLY_AKM_PSES_MANAGEVOLUMEFROMA_HARD: sub +2(ix)
   864E 30 01         [12] 1357     jr nc,PLY_AKM_PSES_MVFA_NOOVERFLOW
   8650 AF            [ 4] 1358     xor a
   8651 FD 77 01      [19] 1359 PLY_AKM_PSES_MVFA_NOOVERFLOW: ld +1(iy),a
   8654 C9            [10] 1360     ret 
   8655 00 00              1361 PLY_AKM_CHANNEL1_SOUNDEFFECTDATA: .dw 0
   8657 00                 1362 PLY_AKM_CHANNEL1_SOUNDEFFECTINVERTEDVOLUME: .db 0
   8658 00                 1363 PLY_AKM_CHANNEL1_SOUNDEFFECTCURRENTSTEP: .db 0
   8659 00                 1364 PLY_AKM_CHANNEL1_SOUNDEFFECTSPEED: .db 0
   865A 00                 1365     .db 0
   865B 00                 1366     .db 0
   865C 00                 1367     .db 0
   865D 00                 1368 PLY_AKM_CHANNEL2_SOUNDEFFECTDATA: .db 0
   865E 00                 1369     .db 0
   865F 00                 1370     .db 0
   8660 00                 1371     .db 0
   8661 00                 1372     .db 0
   8662 00                 1373     .db 0
   8663 00                 1374     .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 27.
Hexadecimal [16-Bits]



   8664 00                 1375     .db 0
   8665 00                 1376 PLY_AKM_CHANNEL3_SOUNDEFFECTDATA: .db 0
   8666 00                 1377     .db 0
   8667 00                 1378     .db 0
   8668 00                 1379     .db 0
   8669 00                 1380     .db 0
   866A 00                 1381     .db 0
   866B 00                 1382     .db 0
   866C 00                 1383     .db 0
   866D                    1384 _PLY_AKM_INIT::
   866D 11 81 87      [10] 1385 PLY_AKM_INIT: ld de,#PLY_AKM_READLINE+1
   8670 ED A0         [16] 1386     ldi
   8672 ED A0         [16] 1387     ldi
   8674 11 57 8B      [10] 1388     ld de,#PLY_AKM_PTARPEGGIOS+1
   8677 ED A0         [16] 1389     ldi
   8679 ED A0         [16] 1390     ldi
   867B 11 89 8B      [10] 1391     ld de,#PLY_AKM_PTPITCHES+1
   867E ED A0         [16] 1392     ldi
   8680 ED A0         [16] 1393     ldi
   8682 87            [ 4] 1394     add a,a
   8683 5F            [ 4] 1395     ld e,a
   8684 16 00         [ 7] 1396     ld d,#0
   8686 19            [11] 1397     add hl,de
   8687 7E            [ 7] 1398     ld a,(hl)
   8688 23            [ 6] 1399     inc hl
   8689 66            [ 7] 1400     ld h,(hl)
   868A 6F            [ 4] 1401     ld l,a
   868B DD 21 D1 86   [14] 1402     ld ix,#PLY_AKM_INITVARS_START
   868F 3E 0D         [ 7] 1403     ld a,#13
   8691 DD 5E 00      [19] 1404 PLY_AKM_INITVARS_LOOP: ld e,+0(ix)
   8694 DD 56 01      [19] 1405     ld d,+1(ix)
   8697 DD 23         [10] 1406     inc ix
   8699 DD 23         [10] 1407     inc ix
   869B ED A0         [16] 1408     ldi
   869D 3D            [ 4] 1409     dec a
   869E 20 F1         [12] 1410     jr nz,PLY_AKM_INITVARS_LOOP
   86A0 32 0E 87      [13] 1411     ld (PLY_AKM_PATTERNREMAININGHEIGHT+1),a
   86A3 EB            [ 4] 1412     ex de,hl
   86A4 21 1D 87      [10] 1413     ld hl,#PLY_AKM_PTLINKER+1
   86A7 73            [ 7] 1414     ld (hl),e
   86A8 23            [ 6] 1415     inc hl
   86A9 72            [ 7] 1416     ld (hl),d
   86AA 21 AC 8B      [10] 1417     ld hl,#PLY_AKM_TRACK1_DATA
   86AD 11 AD 8B      [10] 1418     ld de,#PLY_AKM_TRACK1_TRANSPOSITION
   86B0 01 23 00      [10] 1419     ld bc,#35
   86B3 77            [ 7] 1420     ld (hl),a
   86B4 ED B0         [21] 1421     ldir
   86B6 3A 09 87      [13] 1422     ld a,(PLY_AKM_SPEED+1)
   86B9 3D            [ 4] 1423     dec a
   86BA 32 06 87      [13] 1424     ld (PLY_AKM_TICKCOUNTER+1),a
   86BD 2A 81 87      [16] 1425     ld hl,(PLY_AKM_READLINE+1)
   86C0 5E            [ 7] 1426     ld e,(hl)
   86C1 23            [ 6] 1427     inc hl
   86C2 56            [ 7] 1428     ld d,(hl)
   86C3 13            [ 6] 1429     inc de
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 28.
Hexadecimal [16-Bits]



   86C4 ED 53 B6 8B   [20] 1430     ld (PLY_AKM_TRACK1_PTINSTRUMENT),de
   86C8 ED 53 DA 8B   [20] 1431     ld (PLY_AKM_TRACK2_PTINSTRUMENT),de
   86CC ED 53 FE 8B   [20] 1432     ld (PLY_AKM_TRACK3_PTINSTRUMENT),de
   86D0 C9            [10] 1433     ret 
   86D1 84 87              1434 PLY_AKM_INITVARS_START: .dw PLY_AKM_NOTEINDEXTABLE+1
   86D3 85 87              1435     .dw PLY_AKM_NOTEINDEXTABLE+2
   86D5 19 87              1436     .dw PLY_AKM_LINKER+1
   86D7 1A 87              1437     .dw PLY_AKM_LINKER+2
   86D9 09 87              1438     .dw PLY_AKM_SPEED+1
   86DB BF 88              1439     .dw PLY_AKM_RT_PRIMARYINSTRUMENT+1
   86DD BB 88              1440     .dw PLY_AKM_RT_SECONDARYINSTRUMENT+1
   86DF 09 89              1441     .dw PLY_AKM_RT_PRIMARYWAIT+1
   86E1 0D 89              1442     .dw PLY_AKM_RT_SECONDARYWAIT+1
   86E3 2A 87              1443     .dw PLY_AKM_DEFAULTSTARTNOTEINTRACKS+1
   86E5 35 87              1444     .dw PLY_AKM_DEFAULTSTARTINSTRUMENTINTRACKS+1
   86E7 40 87              1445     .dw PLY_AKM_DEFAULTSTARTWAITINTRACKS+1
   86E9 6B 88              1446     .dw PLY_AKM_FLAGNOTEANDEFFECTINCELL+1
   86EB                    1447 PLY_AKM_INITVARS_END:
   86EB                    1448 _PLY_AKM_STOP::
   86EB ED 73 05 88   [20] 1449 PLY_AKM_STOP: ld (PLY_AKM_SENDPSGREGISTEREND+1),sp
   86EF AF            [ 4] 1450     xor a
   86F0 32 19 8C      [13] 1451     ld (PLY_AKM_TRACK1_VOLUME),a
   86F3 32 25 8C      [13] 1452     ld (PLY_AKM_TRACK2_VOLUME),a
   86F6 32 31 8C      [13] 1453     ld (PLY_AKM_TRACK3_VOLUME),a
   86F9 3E 3F         [ 7] 1454     ld a,#63
   86FB 32 41 8C      [13] 1455     ld (PLY_AKM_MIXERREGISTER),a
   86FE C3 D8 87      [10] 1456     jp PLY_AKM_SENDPSG
   8701                    1457 _PLY_AKM_PLAY::
   8701 ED 73 05 88   [20] 1458 PLY_AKM_PLAY: ld (PLY_AKM_SENDPSGREGISTEREND+1),sp
   8705 3E 00         [ 7] 1459 PLY_AKM_TICKCOUNTER: ld a,#0
   8707 3C            [ 4] 1460     inc a
   8708 FE 01         [ 7] 1461 PLY_AKM_SPEED: cp #1
   870A C2 9D 87      [10] 1462     jp nz,PLY_AKM_TICKCOUNTERMANAGED
   870D 3E 00         [ 7] 1463 PLY_AKM_PATTERNREMAININGHEIGHT: ld a,#0
   870F D6 01         [ 7] 1464     sub #1
   8711 38 05         [12] 1465     jr c,PLY_AKM_LINKER
   8713 32 0E 87      [13] 1466     ld (PLY_AKM_PATTERNREMAININGHEIGHT+1),a
   8716 18 68         [12] 1467     jr PLY_AKM_READLINE
   8718                    1468 PLY_AKM_LINKER:
   8718 11 00 00      [10] 1469 PLY_AKM_TRACKINDEX: ld de,#0
   871B D9            [ 4] 1470     exx
   871C 21 00 00      [10] 1471 PLY_AKM_PTLINKER: ld hl,#0
   871F AF            [ 4] 1472 PLY_AKM_LINKERPOSTPT: xor a
   8720 32 AC 8B      [13] 1473     ld (PLY_AKM_TRACK1_DATA),a
   8723 32 D0 8B      [13] 1474     ld (PLY_AKM_TRACK1_DATA_END),a
   8726 32 F4 8B      [13] 1475     ld (PLY_AKM_TRACK2_DATA_END),a
   8729 3E 00         [ 7] 1476 PLY_AKM_DEFAULTSTARTNOTEINTRACKS: ld a,#0
   872B 32 B3 8B      [13] 1477     ld (PLY_AKM_TRACK1_ESCAPENOTE),a
   872E 32 D7 8B      [13] 1478     ld (PLY_AKM_TRACK2_ESCAPENOTE),a
   8731 32 FB 8B      [13] 1479     ld (PLY_AKM_TRACK3_ESCAPENOTE),a
   8734 3E 00         [ 7] 1480 PLY_AKM_DEFAULTSTARTINSTRUMENTINTRACKS: ld a,#0
   8736 32 B4 8B      [13] 1481     ld (PLY_AKM_TRACK1_ESCAPEINSTRUMENT),a
   8739 32 D8 8B      [13] 1482     ld (PLY_AKM_TRACK2_ESCAPEINSTRUMENT),a
   873C 32 FC 8B      [13] 1483     ld (PLY_AKM_TRACK3_ESCAPEINSTRUMENT),a
   873F 3E 00         [ 7] 1484 PLY_AKM_DEFAULTSTARTWAITINTRACKS: ld a,#0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 29.
Hexadecimal [16-Bits]



   8741 32 B5 8B      [13] 1485     ld (PLY_AKM_TRACK1_ESCAPEWAIT),a
   8744 32 D9 8B      [13] 1486     ld (PLY_AKM_TRACK2_ESCAPEWAIT),a
   8747 32 FD 8B      [13] 1487     ld (PLY_AKM_TRACK3_ESCAPEWAIT),a
   874A 46            [ 7] 1488     ld b,(hl)
   874B 23            [ 6] 1489     inc hl
   874C CB 18         [ 8] 1490     rr b
   874E 30 08         [12] 1491     jr nc,PLY_AKM_LINKERAFTERSPEEDCHANGE
   8750 7E            [ 7] 1492     ld a,(hl)
   8751 23            [ 6] 1493     inc hl
   8752 7E            [ 7] 1494     ld a,(hl)
   8753 23            [ 6] 1495     inc hl
   8754 66            [ 7] 1496     ld h,(hl)
   8755 6F            [ 4] 1497     ld l,a
   8756 18 C7         [12] 1498     jr PLY_AKM_LINKERPOSTPT
   8758 CB 18         [ 8] 1499 PLY_AKM_LINKERAFTERSPEEDCHANGE: rr b
   875A 30 07         [12] 1500     jr nc,PLY_AKM_LINKERUSEPREVIOUSHEIGHT
   875C 7E            [ 7] 1501     ld a,(hl)
   875D 23            [ 6] 1502     inc hl
   875E 32 64 87      [13] 1503     ld (PLY_AKM_LINKERUSEPREVIOUSHEIGHT+1),a
   8761 18 02         [12] 1504     jr PLY_AKM_LINKERSETREMAININGHEIGHT
   8763                    1505 PLY_AKM_LINKERUSEPREVIOUSHEIGHT:
   8763 3E 00         [ 7] 1506 PLY_AKM_LINKERPREVIOUSREMAININGHEIGHT: ld a,#0
   8765 32 0E 87      [13] 1507 PLY_AKM_LINKERSETREMAININGHEIGHT: ld (PLY_AKM_PATTERNREMAININGHEIGHT+1),a
   8768 DD 21 AC 8B   [14] 1508     ld ix,#PLY_AKM_TRACK1_DATA
   876C CD 08 88      [17] 1509     call PLY_AKM_CHECKTRANSPOSITIONANDTRACK
   876F DD 21 D0 8B   [14] 1510     ld ix,#PLY_AKM_TRACK1_DATA_END
   8773 CD 08 88      [17] 1511     call PLY_AKM_CHECKTRANSPOSITIONANDTRACK
   8776 DD 21 F4 8B   [14] 1512     ld ix,#PLY_AKM_TRACK2_DATA_END
   877A CD 08 88      [17] 1513     call PLY_AKM_CHECKTRANSPOSITIONANDTRACK
   877D 22 1D 87      [16] 1514     ld (PLY_AKM_PTLINKER+1),hl
   8780                    1515 PLY_AKM_READLINE:
   8780 11 00 00      [10] 1516 PLY_AKM_PTINSTRUMENTS: ld de,#0
   8783 01 00 00      [10] 1517 PLY_AKM_NOTEINDEXTABLE: ld bc,#0
   8786 D9            [ 4] 1518     exx
   8787 DD 21 AC 8B   [14] 1519     ld ix,#PLY_AKM_TRACK1_DATA
   878B CD 54 88      [17] 1520     call PLY_AKM_READTRACK
   878E DD 21 D0 8B   [14] 1521     ld ix,#PLY_AKM_TRACK1_DATA_END
   8792 CD 54 88      [17] 1522     call PLY_AKM_READTRACK
   8795 DD 21 F4 8B   [14] 1523     ld ix,#PLY_AKM_TRACK2_DATA_END
   8799 CD 54 88      [17] 1524     call PLY_AKM_READTRACK
   879C AF            [ 4] 1525     xor a
   879D 32 06 87      [13] 1526 PLY_AKM_TICKCOUNTERMANAGED: ld (PLY_AKM_TICKCOUNTER+1),a
   87A0 11 50 8C      [10] 1527     ld de,#PLY_AKM_PERIODTABLE
   87A3 D9            [ 4] 1528     exx
   87A4 0E E0         [ 7] 1529     ld c,#224
   87A6 DD 21 AC 8B   [14] 1530     ld ix,#PLY_AKM_TRACK1_DATA
   87AA CD 54 89      [17] 1531     call PLY_AKM_MANAGEEFFECTS
   87AD FD 21 18 8C   [14] 1532     ld iy,#PLY_AKM_TRACK3_DATA_END
   87B1 CD F3 89      [17] 1533     call PLY_AKM_PLAYSOUNDSTREAM
   87B4 CB 39         [ 8] 1534     srl c
   87B6 DD 21 D0 8B   [14] 1535     ld ix,#PLY_AKM_TRACK1_DATA_END
   87BA CD 54 89      [17] 1536     call PLY_AKM_MANAGEEFFECTS
   87BD FD 21 24 8C   [14] 1537     ld iy,#PLY_AKM_TRACK2_REGISTERS
   87C1 CD F3 89      [17] 1538     call PLY_AKM_PLAYSOUNDSTREAM
   87C4 CB 19         [ 8] 1539     rr c
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 30.
Hexadecimal [16-Bits]



   87C6 DD 21 F4 8B   [14] 1540     ld ix,#PLY_AKM_TRACK2_DATA_END
   87CA CD 54 89      [17] 1541     call PLY_AKM_MANAGEEFFECTS
   87CD FD 21 30 8C   [14] 1542     ld iy,#PLY_AKM_TRACK3_REGISTERS
   87D1 CD F3 89      [17] 1543     call PLY_AKM_PLAYSOUNDSTREAM
   87D4 79            [ 4] 1544     ld a,c
   87D5 CD A2 85      [17] 1545     call PLY_AKM_PLAYSOUNDEFFECTSSTREAM
   87D8 31 18 8C      [10] 1546 PLY_AKM_SENDPSG: ld sp,#PLY_AKM_TRACK3_DATA_END
   87DB 01 80 F6      [10] 1547     ld bc,#63104
   87DE 3E C0         [ 7] 1548     ld a,#192
   87E0 11 F6 F4      [10] 1549     ld de,#62710
   87E3 ED 79         [12] 1550     out (c),a
   87E5 E1            [10] 1551 PLY_AKM_SENDPSGREGISTER: pop hl
   87E6 42            [ 4] 1552 PLY_AKM_SENDPSGREGISTERAFTERPOP: ld b,d
   87E7 ED 69         [12] 1553     out (c),l
   87E9 43            [ 4] 1554     ld b,e
   87EA ED                 1555     .db 237
   87EB 71                 1556     .db 113
   87EC 42            [ 4] 1557     ld b,d
   87ED ED 61         [12] 1558     out (c),h
   87EF 43            [ 4] 1559     ld b,e
   87F0 ED 49         [12] 1560     out (c),c
   87F2 ED 79         [12] 1561     out (c),a
   87F4 C9            [10] 1562     ret 
   87F5                    1563 PLY_AKM_SENDPSGREGISTERR13:
   87F5 3E 00         [ 7] 1564 PLY_AKM_SETREG13: ld a,#0
   87F7 FE 00         [ 7] 1565 PLY_AKM_SETREG13OLD: cp #0
   87F9 28 09         [12] 1566     jr z,PLY_AKM_SENDPSGREGISTEREND
   87FB 32 F8 87      [13] 1567     ld (PLY_AKM_SETREG13OLD+1),a
   87FE 67            [ 4] 1568     ld h,a
   87FF 2E 0D         [ 7] 1569     ld l,#13
   8801 3E C0         [ 7] 1570     ld a,#192
   8803 C9            [10] 1571     ret 
   8804                    1572 PLY_AKM_SENDPSGREGISTEREND:
   8804 31 00 00      [10] 1573 PLY_AKM_SAVESP: ld sp,#0
   8807 C9            [10] 1574     ret 
   8808 CB 18         [ 8] 1575 PLY_AKM_CHECKTRANSPOSITIONANDTRACK: rr b
   880A 30 05         [12] 1576     jr nc,PLY_AKM_CHECKTRANSPOSITIONANDTRACK_AFTERTRANSPOSITION
   880C 7E            [ 7] 1577     ld a,(hl)
   880D DD 77 01      [19] 1578     ld +1(ix),a
   8810 23            [ 6] 1579     inc hl
   8811 CB 18         [ 8] 1580 PLY_AKM_CHECKTRANSPOSITIONANDTRACK_AFTERTRANSPOSITION: rr b
   8813 30 32         [12] 1581     jr nc,PLY_AKM_CHECKTRANSPOSITIONANDTRACK_NONEWTRACK
   8815 7E            [ 7] 1582     ld a,(hl)
   8816 23            [ 6] 1583     inc hl
   8817 CB 27         [ 8] 1584     sla a
   8819 30 16         [12] 1585     jr nc,PLY_AKM_CHECKTRANSPOSITIONANDTRACK_TRACKOFFSET
   881B D9            [ 4] 1586     exx
   881C 6F            [ 4] 1587     ld l,a
   881D 26 00         [ 7] 1588     ld h,#0
   881F 19            [11] 1589     add hl,de
   8820 7E            [ 7] 1590     ld a,(hl)
   8821 DD 77 02      [19] 1591     ld +2(ix),a
   8824 DD 77 04      [19] 1592     ld +4(ix),a
   8827 23            [ 6] 1593     inc hl
   8828 7E            [ 7] 1594     ld a,(hl)
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 31.
Hexadecimal [16-Bits]



   8829 DD 77 03      [19] 1595     ld +3(ix),a
   882C DD 77 05      [19] 1596     ld +5(ix),a
   882F D9            [ 4] 1597     exx
   8830 C9            [10] 1598     ret 
   8831 1F            [ 4] 1599 PLY_AKM_CHECKTRANSPOSITIONANDTRACK_TRACKOFFSET: rra 
   8832 57            [ 4] 1600     ld d,a
   8833 5E            [ 7] 1601     ld e,(hl)
   8834 23            [ 6] 1602     inc hl
   8835 4D            [ 4] 1603     ld c,l
   8836 7C            [ 4] 1604     ld a,h
   8837 19            [11] 1605     add hl,de
   8838 DD                 1606     .db 221
   8839 75                 1607     .db 117
   883A 02                 1608     .db +2
   883B DD                 1609     .db 221
   883C 74                 1610     .db 116
   883D 03                 1611     .db +3
   883E DD                 1612     .db 221
   883F 75                 1613     .db 117
   8840 04                 1614     .db +4
   8841 DD                 1615     .db 221
   8842 74                 1616     .db 116
   8843 05                 1617     .db +5
   8844 69            [ 4] 1618     ld l,c
   8845 67            [ 4] 1619     ld h,a
   8846 C9            [10] 1620     ret 
   8847 DD 7E 02      [19] 1621 PLY_AKM_CHECKTRANSPOSITIONANDTRACK_NONEWTRACK: ld a,+2(ix)
   884A DD 77 04      [19] 1622     ld +4(ix),a
   884D DD 7E 03      [19] 1623     ld a,+3(ix)
   8850 DD 77 05      [19] 1624     ld +5(ix),a
   8853 C9            [10] 1625     ret 
   8854 DD 7E 00      [19] 1626 PLY_AKM_READTRACK: ld a,+0(ix)
   8857 D6 01         [ 7] 1627     sub #1
   8859 38 04         [12] 1628     jr c,PLY_AKM_RT_NOEMPTYCELL
   885B DD 77 00      [19] 1629     ld +0(ix),a
   885E C9            [10] 1630     ret 
   885F DD 6E 04      [19] 1631 PLY_AKM_RT_NOEMPTYCELL: ld l,+4(ix)
   8862 DD 66 05      [19] 1632     ld h,+5(ix)
   8865 46            [ 7] 1633 PLY_AKM_RT_GETDATABYTE: ld b,(hl)
   8866 23            [ 6] 1634     inc hl
   8867 78            [ 4] 1635     ld a,b
   8868 E6 0F         [ 7] 1636     and #15
   886A FE 0C         [ 7] 1637 PLY_AKM_FLAGNOTEANDEFFECTINCELL: cp #12
   886C 38 26         [12] 1638     jr c,PLY_AKM_RT_NOTEREFERENCE
   886E D6 0C         [ 7] 1639     sub #12
   8870 28 12         [12] 1640     jr z,PLY_AKM_RT_NOTEANDEFFECTS
   8872 3D            [ 4] 1641     dec a
   8873 28 15         [12] 1642     jr z,PLY_AKM_RT_NONOTEMAYBEEFFECTS
   8875 3D            [ 4] 1643     dec a
   8876 28 05         [12] 1644     jr z,PLY_AKM_RT_NEWESCAPENOTE
   8878 DD 7E 07      [19] 1645     ld a,+7(ix)
   887B 18 1E         [12] 1646     jr PLY_AKM_RT_AFTERNOTEREAD
   887D 7E            [ 7] 1647 PLY_AKM_RT_NEWESCAPENOTE: ld a,(hl)
   887E DD 77 07      [19] 1648     ld +7(ix),a
   8881 23            [ 6] 1649     inc hl
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 32.
Hexadecimal [16-Bits]



   8882 18 17         [12] 1650     jr PLY_AKM_RT_AFTERNOTEREAD
   8884 3D            [ 4] 1651 PLY_AKM_RT_NOTEANDEFFECTS: dec a
   8885 32 12 89      [13] 1652     ld (PLY_AKM_RT_READEFFECTSFLAG+1),a
   8888 18 DB         [12] 1653     jr PLY_AKM_RT_GETDATABYTE
   888A CB 60         [ 8] 1654 PLY_AKM_RT_NONOTEMAYBEEFFECTS: bit 4,b
   888C 28 61         [12] 1655     jr z,PLY_AKM_RT_READWAITFLAGS
   888E 78            [ 4] 1656     ld a,b
   888F 32 12 89      [13] 1657     ld (PLY_AKM_RT_READEFFECTSFLAG+1),a
   8892 18 5B         [12] 1658     jr PLY_AKM_RT_READWAITFLAGS
   8894 D9            [ 4] 1659 PLY_AKM_RT_NOTEREFERENCE: exx
   8895 6F            [ 4] 1660     ld l,a
   8896 26 00         [ 7] 1661     ld h,#0
   8898 09            [11] 1662     add hl,bc
   8899 7E            [ 7] 1663     ld a,(hl)
   889A D9            [ 4] 1664     exx
   889B DD 86 01      [19] 1665 PLY_AKM_RT_AFTERNOTEREAD: add a,+1(ix)
   889E DD 77 06      [19] 1666     ld +6(ix),a
   88A1 78            [ 4] 1667     ld a,b
   88A2 E6 30         [ 7] 1668     and #48
   88A4 28 0F         [12] 1669     jr z,PLY_AKM_RT_SAMEESCAPEINSTRUMENT
   88A6 FE 10         [ 7] 1670     cp #16
   88A8 28 14         [12] 1671     jr z,PLY_AKM_RT_PRIMARYINSTRUMENT
   88AA FE 20         [ 7] 1672     cp #32
   88AC 28 0C         [12] 1673     jr z,PLY_AKM_RT_SECONDARYINSTRUMENT
   88AE 7E            [ 7] 1674     ld a,(hl)
   88AF 23            [ 6] 1675     inc hl
   88B0 DD 77 08      [19] 1676     ld +8(ix),a
   88B3 18 0B         [12] 1677     jr PLY_AKM_RT_STORECURRENTINSTRUMENT
   88B5 DD 7E 08      [19] 1678 PLY_AKM_RT_SAMEESCAPEINSTRUMENT: ld a,+8(ix)
   88B8 18 06         [12] 1679     jr PLY_AKM_RT_STORECURRENTINSTRUMENT
   88BA                    1680 PLY_AKM_RT_SECONDARYINSTRUMENT:
   88BA 3E 00         [ 7] 1681 PLY_AKM_SECONDARYINSTRUMENT: ld a,#0
   88BC 18 02         [12] 1682     jr PLY_AKM_RT_STORECURRENTINSTRUMENT
   88BE                    1683 PLY_AKM_RT_PRIMARYINSTRUMENT:
   88BE 3E 00         [ 7] 1684 PLY_AKM_PRIMARYINSTRUMENT: ld a,#0
   88C0 D9            [ 4] 1685 PLY_AKM_RT_STORECURRENTINSTRUMENT: exx
   88C1 87            [ 4] 1686     add a,a
   88C2 6F            [ 4] 1687     ld l,a
   88C3 26 00         [ 7] 1688     ld h,#0
   88C5 19            [11] 1689     add hl,de
   88C6 7E            [ 7] 1690     ld a,(hl)
   88C7 23            [ 6] 1691     inc hl
   88C8 66            [ 7] 1692     ld h,(hl)
   88C9 6F            [ 4] 1693     ld l,a
   88CA 7E            [ 7] 1694     ld a,(hl)
   88CB 23            [ 6] 1695     inc hl
   88CC DD 77 0D      [19] 1696     ld +13(ix),a
   88CF DD                 1697     .db 221
   88D0 75                 1698     .db 117
   88D1 0A                 1699     .db +10
   88D2 DD                 1700     .db 221
   88D3 74                 1701     .db 116
   88D4 0B                 1702     .db +11
   88D5 D9            [ 4] 1703     exx
   88D6 AF            [ 4] 1704     xor a
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 33.
Hexadecimal [16-Bits]



   88D7 DD 77 0C      [19] 1705     ld +12(ix),a
   88DA DD 77 0F      [19] 1706     ld +15(ix),a
   88DD DD 77 10      [19] 1707     ld +16(ix),a
   88E0 DD 77 11      [19] 1708     ld +17(ix),a
   88E3 DD 77 18      [19] 1709     ld +24(ix),a
   88E6 DD 77 19      [19] 1710     ld +25(ix),a
   88E9 DD 77 1F      [19] 1711     ld +31(ix),a
   88EC DD 77 20      [19] 1712     ld +32(ix),a
   88EF 78            [ 4] 1713 PLY_AKM_RT_READWAITFLAGS: ld a,b
   88F0 E6 C0         [ 7] 1714     and #192
   88F2 28 0F         [12] 1715     jr z,PLY_AKM_RT_SAMEESCAPEWAIT
   88F4 FE 40         [ 7] 1716     cp #64
   88F6 28 10         [12] 1717     jr z,PLY_AKM_RT_PRIMARYWAIT
   88F8 FE 80         [ 7] 1718     cp #128
   88FA 28 10         [12] 1719     jr z,PLY_AKM_RT_SECONDARYWAIT
   88FC 7E            [ 7] 1720     ld a,(hl)
   88FD 23            [ 6] 1721     inc hl
   88FE DD 77 09      [19] 1722     ld +9(ix),a
   8901 18 0B         [12] 1723     jr PLY_AKM_RT_STORECURRENTWAIT
   8903 DD 7E 09      [19] 1724 PLY_AKM_RT_SAMEESCAPEWAIT: ld a,+9(ix)
   8906 18 06         [12] 1725     jr PLY_AKM_RT_STORECURRENTWAIT
   8908                    1726 PLY_AKM_RT_PRIMARYWAIT:
   8908 3E 00         [ 7] 1727 PLY_AKM_PRIMARYWAIT: ld a,#0
   890A 18 02         [12] 1728     jr PLY_AKM_RT_STORECURRENTWAIT
   890C                    1729 PLY_AKM_RT_SECONDARYWAIT:
   890C 3E 00         [ 7] 1730 PLY_AKM_SECONDARYWAIT: ld a,#0
   890E DD 77 00      [19] 1731 PLY_AKM_RT_STORECURRENTWAIT: ld +0(ix),a
   8911 3E 00         [ 7] 1732 PLY_AKM_RT_READEFFECTSFLAG: ld a,#0
   8913 B7            [ 4] 1733     or a
   8914 20 07         [12] 1734     jr nz,PLY_AKM_RT_READEFFECTS
   8916 DD                 1735 PLY_AKM_RT_AFTEREFFECTS: .db 221
   8917 75                 1736     .db 117
   8918 04                 1737     .db +4
   8919 DD                 1738     .db 221
   891A 74                 1739     .db 116
   891B 05                 1740     .db +5
   891C C9            [10] 1741     ret 
   891D AF            [ 4] 1742 PLY_AKM_RT_READEFFECTS: xor a
   891E 32 12 89      [13] 1743     ld (PLY_AKM_RT_READEFFECTSFLAG+1),a
   8921 FD 21 20 8B   [14] 1744 PLY_AKM_RT_READEFFECT: ld iy,#PLY_AKM_EFFECTTABLE
   8925 46            [ 7] 1745     ld b,(hl)
   8926 78            [ 4] 1746     ld a,b
   8927 23            [ 6] 1747     inc hl
   8928 E6 0E         [ 7] 1748     and #14
   892A 5F            [ 4] 1749     ld e,a
   892B 16 00         [ 7] 1750     ld d,#0
   892D FD 19         [15] 1751     add iy,de
   892F 78            [ 4] 1752     ld a,b
   8930 1F            [ 4] 1753     rra 
   8931 1F            [ 4] 1754     rra 
   8932 1F            [ 4] 1755     rra 
   8933 1F            [ 4] 1756     rra 
   8934 E6 0F         [ 7] 1757     and #15
   8936 FD E9         [ 8] 1758     jp (iy)
   8938 CB 40         [ 8] 1759 PLY_AKM_RT_READEFFECT_RETURN: bit 0,b
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 34.
Hexadecimal [16-Bits]



   893A 20 E5         [12] 1760     jr nz,PLY_AKM_RT_READEFFECT
   893C 18 D8         [12] 1761     jr PLY_AKM_RT_AFTEREFFECTS
   893E 7E            [ 7] 1762 PLY_AKM_RT_WAITLONG: ld a,(hl)
   893F 23            [ 6] 1763     inc hl
   8940 DD 77 00      [19] 1764     ld +0(ix),a
   8943 18 08         [12] 1765     jr PLY_AKM_RT_CELLREAD
   8945 78            [ 4] 1766 PLY_AKM_RT_WAITSHORT: ld a,b
   8946 07            [ 4] 1767     rlca 
   8947 07            [ 4] 1768     rlca 
   8948 E6 03         [ 7] 1769     and #3
   894A DD 77 00      [19] 1770     ld +0(ix),a
   894D DD                 1771 PLY_AKM_RT_CELLREAD: .db 221
   894E 75                 1772     .db 117
   894F 04                 1773     .db +4
   8950 DD                 1774     .db 221
   8951 74                 1775     .db 116
   8952 05                 1776     .db +5
   8953 C9            [10] 1777     ret 
   8954 DD 7E 0F      [19] 1778 PLY_AKM_MANAGEEFFECTS: ld a,+15(ix)
   8957 B7            [ 4] 1779     or a
   8958 28 28         [12] 1780     jr z,PLY_AKM_ME_PITCHUPDOWNFINISHED
   895A DD 6E 12      [19] 1781     ld l,+18(ix)
   895D DD 66 10      [19] 1782     ld h,+16(ix)
   8960 DD 5E 13      [19] 1783     ld e,+19(ix)
   8963 DD 56 14      [19] 1784     ld d,+20(ix)
   8966 DD 7E 11      [19] 1785     ld a,+17(ix)
   8969 CB 7A         [ 8] 1786     bit 7,d
   896B 20 05         [12] 1787     jr nz,PLY_AKM_ME_PITCHUPDOWN_NEGATIVESPEED
   896D 19            [11] 1788 PLY_AKM_ME_PITCHUPDOWN_POSITIVESPEED: add hl,de
   896E CE 00         [ 7] 1789     adc a,#0
   8970 18 07         [12] 1790     jr PLY_AKM_ME_PITCHUPDOWN_SAVE
   8972 CB BA         [ 8] 1791 PLY_AKM_ME_PITCHUPDOWN_NEGATIVESPEED: res 7,d
   8974 B7            [ 4] 1792     or a
   8975 ED 52         [15] 1793     sbc hl,de
   8977 DE 00         [ 7] 1794     sbc a,#0
   8979 DD 77 11      [19] 1795 PLY_AKM_ME_PITCHUPDOWN_SAVE: ld +17(ix),a
   897C DD                 1796     .db 221
   897D 75                 1797     .db 117
   897E 12                 1798     .db +18
   897F DD                 1799     .db 221
   8980 74                 1800     .db 116
   8981 10                 1801     .db +16
   8982 DD 7E 15      [19] 1802 PLY_AKM_ME_PITCHUPDOWNFINISHED: ld a,+21(ix)
   8985 B7            [ 4] 1803     or a
   8986 28 30         [12] 1804     jr z,PLY_AKM_ME_ARPEGGIOTABLEFINISHED
   8988 DD 5E 16      [19] 1805     ld e,+22(ix)
   898B DD 56 17      [19] 1806     ld d,+23(ix)
   898E DD 6E 18      [19] 1807     ld l,+24(ix)
   8991 26 00         [ 7] 1808     ld h,#0
   8993 19            [11] 1809     add hl,de
   8994 7E            [ 7] 1810     ld a,(hl)
   8995 CB 2F         [ 8] 1811     sra a
   8997 DD 77 1B      [19] 1812     ld +27(ix),a
   899A DD 7E 19      [19] 1813     ld a,+25(ix)
   899D DD BE 1A      [19] 1814     cp +26(ix)
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 35.
Hexadecimal [16-Bits]



   89A0 38 12         [12] 1815     jr c,PLY_AKM_ME_ARPEGGIOTABLE_SPEEDNOTREACHED
   89A2 DD 36 19 00   [19] 1816     ld +25(ix),#0
   89A6 DD 34 18      [23] 1817     inc +24(ix)
   89A9 23            [ 6] 1818     inc hl
   89AA 7E            [ 7] 1819     ld a,(hl)
   89AB 1F            [ 4] 1820     rra 
   89AC 30 0A         [12] 1821     jr nc,PLY_AKM_ME_ARPEGGIOTABLEFINISHED
   89AE 6F            [ 4] 1822     ld l,a
   89AF DD 77 18      [19] 1823     ld +24(ix),a
   89B2 18 04         [12] 1824     jr PLY_AKM_ME_ARPEGGIOTABLEFINISHED
   89B4 3C            [ 4] 1825 PLY_AKM_ME_ARPEGGIOTABLE_SPEEDNOTREACHED: inc a
   89B5 DD 77 19      [19] 1826     ld +25(ix),a
   89B8 DD 7E 1C      [19] 1827 PLY_AKM_ME_ARPEGGIOTABLEFINISHED: ld a,+28(ix)
   89BB B7            [ 4] 1828     or a
   89BC C8            [11] 1829     ret z
   89BD DD 6E 1D      [19] 1830     ld l,+29(ix)
   89C0 DD 66 1E      [19] 1831     ld h,+30(ix)
   89C3 DD 5E 1F      [19] 1832     ld e,+31(ix)
   89C6 16 00         [ 7] 1833     ld d,#0
   89C8 19            [11] 1834     add hl,de
   89C9 7E            [ 7] 1835     ld a,(hl)
   89CA CB 2F         [ 8] 1836     sra a
   89CC F2 D0 89      [10] 1837     jp p,PLY_AKM_ME_PITCHTABLEENDNOTREACHED_POSITIVE
   89CF 15            [ 4] 1838     dec d
   89D0 DD 77 22      [19] 1839 PLY_AKM_ME_PITCHTABLEENDNOTREACHED_POSITIVE: ld +34(ix),a
   89D3 DD                 1840     .db 221
   89D4 72                 1841     .db 114
   89D5 23                 1842     .db +35
   89D6 DD 7E 20      [19] 1843     ld a,+32(ix)
   89D9 DD BE 21      [19] 1844     cp +33(ix)
   89DC 38 10         [12] 1845     jr c,PLY_AKM_ME_PITCHTABLE_SPEEDNOTREACHED
   89DE DD 36 20 00   [19] 1846     ld +32(ix),#0
   89E2 DD 34 1F      [23] 1847     inc +31(ix)
   89E5 23            [ 6] 1848     inc hl
   89E6 7E            [ 7] 1849     ld a,(hl)
   89E7 1F            [ 4] 1850     rra 
   89E8 D0            [11] 1851     ret nc
   89E9 6F            [ 4] 1852     ld l,a
   89EA DD 77 1F      [19] 1853     ld +31(ix),a
   89ED C9            [10] 1854     ret 
   89EE 3C            [ 4] 1855 PLY_AKM_ME_PITCHTABLE_SPEEDNOTREACHED: inc a
   89EF DD 77 20      [19] 1856     ld +32(ix),a
   89F2 C9            [10] 1857     ret 
   89F3 DD 6E 0A      [19] 1858 PLY_AKM_PLAYSOUNDSTREAM: ld l,+10(ix)
   89F6 DD 66 0B      [19] 1859     ld h,+11(ix)
   89F9 7E            [ 7] 1860 PLY_AKM_PSS_READFIRSTBYTE: ld a,(hl)
   89FA 47            [ 4] 1861     ld b,a
   89FB 23            [ 6] 1862     inc hl
   89FC 1F            [ 4] 1863     rra 
   89FD 38 21         [12] 1864     jr c,PLY_AKM_PSS_SOFTORSOFTANDHARD
   89FF 1F            [ 4] 1865     rra 
   8A00 38 6C         [12] 1866     jr c,PLY_AKM_PSS_SOFTWARETOHARDWARE
   8A02 1F            [ 4] 1867     rra 
   8A03 30 0C         [12] 1868     jr nc,PLY_AKM_PSS_NSNH_NOTENDOFSOUND
   8A05 7E            [ 7] 1869     ld a,(hl)
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 36.
Hexadecimal [16-Bits]



   8A06 23            [ 6] 1870     inc hl
   8A07 66            [ 7] 1871     ld h,(hl)
   8A08 6F            [ 4] 1872     ld l,a
   8A09 DD                 1873     .db 221
   8A0A 75                 1874     .db 117
   8A0B 0A                 1875     .db +10
   8A0C DD                 1876     .db 221
   8A0D 74                 1877     .db 116
   8A0E 0B                 1878     .db +11
   8A0F 18 E8         [12] 1879     jr PLY_AKM_PSS_READFIRSTBYTE
   8A11 CB D1         [ 8] 1880 PLY_AKM_PSS_NSNH_NOTENDOFSOUND: set 2,c
   8A13 CD AE 8A      [17] 1881     call PLY_AKM_PSS_SHARED_ADJUSTVOLUME
   8A16 FD 77 01      [19] 1882     ld +1(iy),a
   8A19 CB 10         [ 8] 1883     rl b
   8A1B DC B6 8A      [17] 1884     call c,PLY_AKM_PSS_READNOISE
   8A1E 18 28         [12] 1885     jr PLY_AKM_PSS_SHARED_STOREINSTRUMENTPOINTER
   8A20 1F            [ 4] 1886 PLY_AKM_PSS_SOFTORSOFTANDHARD: rra 
   8A21 38 3C         [12] 1887     jr c,PLY_AKM_PSS_SOFTANDHARD
   8A23 CD AE 8A      [17] 1888     call PLY_AKM_PSS_SHARED_ADJUSTVOLUME
   8A26 FD 77 01      [19] 1889     ld +1(iy),a
   8A29 16 00         [ 7] 1890     ld d,#0
   8A2B CB 10         [ 8] 1891     rl b
   8A2D 30 08         [12] 1892     jr nc,PLY_AKM_PSS_S_AFTERARPANDORNOISE
   8A2F 7E            [ 7] 1893     ld a,(hl)
   8A30 23            [ 6] 1894     inc hl
   8A31 CB 2F         [ 8] 1895     sra a
   8A33 57            [ 4] 1896     ld d,a
   8A34 DC B6 8A      [17] 1897     call c,PLY_AKM_PSS_READNOISE
   8A37 7A            [ 4] 1898 PLY_AKM_PSS_S_AFTERARPANDORNOISE: ld a,d
   8A38 CD BE 8A      [17] 1899     call PLY_AKM_CALCULATEPERIODFORBASENOTE
   8A3B CB 10         [ 8] 1900     rl b
   8A3D DC FB 8A      [17] 1901     call c,PLY_AKM_READPITCHANDADDTOPERIOD
   8A40 D9            [ 4] 1902     exx
   8A41 FD 75 05      [19] 1903     ld +5(iy),l
   8A44 FD 74 09      [19] 1904     ld +9(iy),h
   8A47 D9            [ 4] 1905     exx
   8A48 DD 7E 0C      [19] 1906 PLY_AKM_PSS_SHARED_STOREINSTRUMENTPOINTER: ld a,+12(ix)
   8A4B DD BE 0D      [19] 1907     cp +13(ix)
   8A4E 30 04         [12] 1908     jr nc,PLY_AKM_PSS_S_SPEEDREACHED
   8A50 DD 34 0C      [23] 1909     inc +12(ix)
   8A53 C9            [10] 1910     ret 
   8A54 DD                 1911 PLY_AKM_PSS_S_SPEEDREACHED: .db 221
   8A55 75                 1912     .db 117
   8A56 0A                 1913     .db +10
   8A57 DD                 1914     .db 221
   8A58 74                 1915     .db 116
   8A59 0B                 1916     .db +11
   8A5A DD 36 0C 00   [19] 1917     ld +12(ix),#0
   8A5E C9            [10] 1918     ret 
   8A5F CD 90 8A      [17] 1919 PLY_AKM_PSS_SOFTANDHARD: call PLY_AKM_PSS_SHARED_READENVBITPITCHARP_SOFTPERIOD_HARDVOL_HARDENV
   8A62 7E            [ 7] 1920     ld a,(hl)
   8A63 32 45 8C      [13] 1921     ld (PLY_AKM_REG11),a
   8A66 23            [ 6] 1922     inc hl
   8A67 7E            [ 7] 1923     ld a,(hl)
   8A68 32 49 8C      [13] 1924     ld (PLY_AKM_REG12),a
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 37.
Hexadecimal [16-Bits]



   8A6B 23            [ 6] 1925     inc hl
   8A6C 18 DA         [12] 1926     jr PLY_AKM_PSS_SHARED_STOREINSTRUMENTPOINTER
   8A6E CD 90 8A      [17] 1927 PLY_AKM_PSS_SOFTWARETOHARDWARE: call PLY_AKM_PSS_SHARED_READENVBITPITCHARP_SOFTPERIOD_HARDVOL_HARDENV
   8A71 78            [ 4] 1928     ld a,b
   8A72 07            [ 4] 1929     rlca 
   8A73 07            [ 4] 1930     rlca 
   8A74 07            [ 4] 1931     rlca 
   8A75 07            [ 4] 1932     rlca 
   8A76 E6 07         [ 7] 1933     and #7
   8A78 D9            [ 4] 1934     exx
   8A79 28 0A         [12] 1935     jr z,PLY_AKM_PSS_STH_RATIOEND
   8A7B CB 3C         [ 8] 1936 PLY_AKM_PSS_STH_RATIOLOOP: srl h
   8A7D CB 1D         [ 8] 1937     rr l
   8A7F 3D            [ 4] 1938     dec a
   8A80 20 F9         [12] 1939     jr nz,PLY_AKM_PSS_STH_RATIOLOOP
   8A82 30 01         [12] 1940     jr nc,PLY_AKM_PSS_STH_RATIOEND
   8A84 23            [ 6] 1941     inc hl
   8A85 7D            [ 4] 1942 PLY_AKM_PSS_STH_RATIOEND: ld a,l
   8A86 32 45 8C      [13] 1943     ld (PLY_AKM_REG11),a
   8A89 7C            [ 4] 1944     ld a,h
   8A8A 32 49 8C      [13] 1945     ld (PLY_AKM_REG12),a
   8A8D D9            [ 4] 1946     exx
   8A8E 18 B8         [12] 1947     jr PLY_AKM_PSS_SHARED_STOREINSTRUMENTPOINTER
   8A90 E6 02         [ 7] 1948 PLY_AKM_PSS_SHARED_READENVBITPITCHARP_SOFTPERIOD_HARDVOL_HARDENV: and #2
   8A92 C6 08         [ 7] 1949     add a,#8
   8A94 32 F6 87      [13] 1950     ld (PLY_AKM_SENDPSGREGISTERR13+1),a
   8A97 FD 36 01 10   [19] 1951     ld +1(iy),#16
   8A9B AF            [ 4] 1952     xor a
   8A9C CB 78         [ 8] 1953     bit 7,b
   8A9E 28 02         [12] 1954     jr z,PLY_AKM_PSS_SHARED_RENVBAP_AFTERARPEGGIO
   8AA0 7E            [ 7] 1955     ld a,(hl)
   8AA1 23            [ 6] 1956     inc hl
   8AA2 CD BE 8A      [17] 1957 PLY_AKM_PSS_SHARED_RENVBAP_AFTERARPEGGIO: call PLY_AKM_CALCULATEPERIODFORBASENOTE
   8AA5 D9            [ 4] 1958     exx
   8AA6 FD 75 05      [19] 1959     ld +5(iy),l
   8AA9 FD 74 09      [19] 1960     ld +9(iy),h
   8AAC D9            [ 4] 1961     exx
   8AAD C9            [10] 1962     ret 
   8AAE E6 0F         [ 7] 1963 PLY_AKM_PSS_SHARED_ADJUSTVOLUME: and #15
   8AB0 DD 96 0E      [19] 1964     sub +14(ix)
   8AB3 D0            [11] 1965     ret nc
   8AB4 AF            [ 4] 1966     xor a
   8AB5 C9            [10] 1967     ret 
   8AB6 7E            [ 7] 1968 PLY_AKM_PSS_READNOISE: ld a,(hl)
   8AB7 23            [ 6] 1969     inc hl
   8AB8 32 3D 8C      [13] 1970     ld (PLY_AKM_NOISEREGISTER),a
   8ABB CB A9         [ 8] 1971     res 5,c
   8ABD C9            [10] 1972     ret 
   8ABE D9            [ 4] 1973 PLY_AKM_CALCULATEPERIODFORBASENOTE: exx
   8ABF 26 00         [ 7] 1974     ld h,#0
   8AC1 DD 86 06      [19] 1975     add a,+6(ix)
   8AC4 DD 86 1B      [19] 1976     add a,+27(ix)
   8AC7 01 0C FF      [10] 1977     ld bc,#65292
   8ACA 04            [ 4] 1978 PLY_AKM_FINDOCTAVE_LOOP: inc b
   8ACB 91            [ 4] 1979     sub c
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 38.
Hexadecimal [16-Bits]



   8ACC 30 FC         [12] 1980     jr nc,PLY_AKM_FINDOCTAVE_LOOP
   8ACE 81            [ 4] 1981     add a,c
   8ACF 87            [ 4] 1982     add a,a
   8AD0 6F            [ 4] 1983     ld l,a
   8AD1 26 00         [ 7] 1984     ld h,#0
   8AD3 19            [11] 1985     add hl,de
   8AD4 7E            [ 7] 1986     ld a,(hl)
   8AD5 23            [ 6] 1987     inc hl
   8AD6 66            [ 7] 1988     ld h,(hl)
   8AD7 6F            [ 4] 1989     ld l,a
   8AD8 78            [ 4] 1990     ld a,b
   8AD9 B7            [ 4] 1991     or a
   8ADA 28 06         [12] 1992     jr z,PLY_AKM_FINDOCTAVE_OCTAVESHIFTLOOP_FINISHED
   8ADC CB 3C         [ 8] 1993 PLY_AKM_FINDOCTAVE_OCTAVESHIFTLOOP: srl h
   8ADE CB 1D         [ 8] 1994     rr l
   8AE0 10 FA         [13] 1995     djnz PLY_AKM_FINDOCTAVE_OCTAVESHIFTLOOP
   8AE2 30 01         [12] 1996 PLY_AKM_FINDOCTAVE_OCTAVESHIFTLOOP_FINISHED: jr nc,PLY_AKM_FINDOCTAVE_FINISHED
   8AE4 23            [ 6] 1997     inc hl
   8AE5 DD 7E 1C      [19] 1998 PLY_AKM_FINDOCTAVE_FINISHED: ld a,+28(ix)
   8AE8 B7            [ 4] 1999     or a
   8AE9 28 07         [12] 2000     jr z,PLY_AKM_CALCULATEPERIODFORBASENOTE_NOPITCHTABLE
   8AEB DD 4E 22      [19] 2001     ld c,+34(ix)
   8AEE DD 46 23      [19] 2002     ld b,+35(ix)
   8AF1 09            [11] 2003     add hl,bc
   8AF2 DD 4E 10      [19] 2004 PLY_AKM_CALCULATEPERIODFORBASENOTE_NOPITCHTABLE: ld c,+16(ix)
   8AF5 DD 46 11      [19] 2005     ld b,+17(ix)
   8AF8 09            [11] 2006     add hl,bc
   8AF9 D9            [ 4] 2007     exx
   8AFA C9            [10] 2008     ret 
   8AFB 7E            [ 7] 2009 PLY_AKM_READPITCHANDADDTOPERIOD: ld a,(hl)
   8AFC 23            [ 6] 2010     inc hl
   8AFD D9            [ 4] 2011     exx
   8AFE 4F            [ 4] 2012     ld c,a
   8AFF D9            [ 4] 2013     exx
   8B00 7E            [ 7] 2014     ld a,(hl)
   8B01 23            [ 6] 2015     inc hl
   8B02 D9            [ 4] 2016     exx
   8B03 47            [ 4] 2017     ld b,a
   8B04 09            [11] 2018     add hl,bc
   8B05 D9            [ 4] 2019     exx
   8B06 C9            [10] 2020     ret 
   8B07 DD 77 0E      [19] 2021 PLY_AKM_EFFECTRESETWITHVOLUME: ld +14(ix),a
   8B0A AF            [ 4] 2022     xor a
   8B0B DD 77 0F      [19] 2023     ld +15(ix),a
   8B0E DD 77 15      [19] 2024     ld +21(ix),a
   8B11 DD 77 1B      [19] 2025     ld +27(ix),a
   8B14 DD 77 1C      [19] 2026     ld +28(ix),a
   8B17 C3 38 89      [10] 2027     jp PLY_AKM_RT_READEFFECT_RETURN
   8B1A DD 77 0E      [19] 2028 PLY_AKM_EFFECTVOLUME: ld +14(ix),a
   8B1D C3 38 89      [10] 2029     jp PLY_AKM_RT_READEFFECT_RETURN
   8B20 18 E5         [12] 2030 PLY_AKM_EFFECTTABLE: jr PLY_AKM_EFFECTRESETWITHVOLUME
   8B22 18 F6         [12] 2031     jr PLY_AKM_EFFECTVOLUME
   8B24 18 08         [12] 2032     jr PLY_AKM_EFFECTPITCHUPDOWN
   8B26 18 21         [12] 2033     jr PLY_AKM_EFFECTARPEGGIOTABLE
   8B28 18 50         [12] 2034     jr PLY_AKM_EFFECTPITCHTABLE
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 39.
Hexadecimal [16-Bits]



   8B2A 18 FE         [12] 2035     jr PLY_AKM_EFFECTPITCHUPDOWN-4
   8B2C 18 FE         [12] 2036     jr PLY_AKM_EFFECTPITCHUPDOWN-2
   8B2E 1F            [ 4] 2037 PLY_AKM_EFFECTPITCHUPDOWN: rra 
   8B2F 30 11         [12] 2038     jr nc,PLY_AKM_EFFECTPITCHUPDOWN_DEACTIVATED
   8B31 DD 36 0F FF   [19] 2039     ld +15(ix),#255
   8B35 7E            [ 7] 2040     ld a,(hl)
   8B36 23            [ 6] 2041     inc hl
   8B37 DD 77 13      [19] 2042     ld +19(ix),a
   8B3A 7E            [ 7] 2043     ld a,(hl)
   8B3B 23            [ 6] 2044     inc hl
   8B3C DD 77 14      [19] 2045     ld +20(ix),a
   8B3F C3 38 89      [10] 2046     jp PLY_AKM_RT_READEFFECT_RETURN
   8B42 DD 36 0F 00   [19] 2047 PLY_AKM_EFFECTPITCHUPDOWN_DEACTIVATED: ld +15(ix),#0
   8B46 C3 38 89      [10] 2048     jp PLY_AKM_RT_READEFFECT_RETURN
   8B49 CD A6 8B      [17] 2049 PLY_AKM_EFFECTARPEGGIOTABLE: call PLY_AKM_EFFECTREADIFESCAPE
   8B4C DD 77 15      [19] 2050     ld +21(ix),a
   8B4F 28 23         [12] 2051     jr z,PLY_AKM_EFFECTARPEGGIOTABLE_STOP
   8B51 87            [ 4] 2052     add a,a
   8B52 D9            [ 4] 2053     exx
   8B53 6F            [ 4] 2054     ld l,a
   8B54 26 00         [ 7] 2055     ld h,#0
   8B56 01 00 00      [10] 2056 PLY_AKM_PTARPEGGIOS: ld bc,#0
   8B59 09            [11] 2057     add hl,bc
   8B5A 7E            [ 7] 2058     ld a,(hl)
   8B5B 23            [ 6] 2059     inc hl
   8B5C 66            [ 7] 2060     ld h,(hl)
   8B5D 6F            [ 4] 2061     ld l,a
   8B5E 7E            [ 7] 2062     ld a,(hl)
   8B5F 23            [ 6] 2063     inc hl
   8B60 DD 77 1A      [19] 2064     ld +26(ix),a
   8B63 DD                 2065     .db 221
   8B64 75                 2066     .db 117
   8B65 16                 2067     .db +22
   8B66 DD                 2068     .db 221
   8B67 74                 2069     .db 116
   8B68 17                 2070     .db +23
   8B69 D9            [ 4] 2071     exx
   8B6A AF            [ 4] 2072     xor a
   8B6B DD 77 18      [19] 2073     ld +24(ix),a
   8B6E DD 77 19      [19] 2074     ld +25(ix),a
   8B71 C3 38 89      [10] 2075     jp PLY_AKM_RT_READEFFECT_RETURN
   8B74 DD 77 1B      [19] 2076 PLY_AKM_EFFECTARPEGGIOTABLE_STOP: ld +27(ix),a
   8B77 C3 38 89      [10] 2077     jp PLY_AKM_RT_READEFFECT_RETURN
   8B7A CD A6 8B      [17] 2078 PLY_AKM_EFFECTPITCHTABLE: call PLY_AKM_EFFECTREADIFESCAPE
   8B7D DD 77 1C      [19] 2079     ld +28(ix),a
   8B80 CA 38 89      [10] 2080     jp z,PLY_AKM_RT_READEFFECT_RETURN
   8B83 87            [ 4] 2081     add a,a
   8B84 D9            [ 4] 2082     exx
   8B85 6F            [ 4] 2083     ld l,a
   8B86 26 00         [ 7] 2084     ld h,#0
   8B88 01 00 00      [10] 2085 PLY_AKM_PTPITCHES: ld bc,#0
   8B8B 09            [11] 2086     add hl,bc
   8B8C 7E            [ 7] 2087     ld a,(hl)
   8B8D 23            [ 6] 2088     inc hl
   8B8E 66            [ 7] 2089     ld h,(hl)
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 40.
Hexadecimal [16-Bits]



   8B8F 6F            [ 4] 2090     ld l,a
   8B90 7E            [ 7] 2091     ld a,(hl)
   8B91 23            [ 6] 2092     inc hl
   8B92 DD 77 21      [19] 2093     ld +33(ix),a
   8B95 DD                 2094     .db 221
   8B96 75                 2095     .db 117
   8B97 1D                 2096     .db +29
   8B98 DD                 2097     .db 221
   8B99 74                 2098     .db 116
   8B9A 1E                 2099     .db +30
   8B9B D9            [ 4] 2100     exx
   8B9C AF            [ 4] 2101     xor a
   8B9D DD 77 1F      [19] 2102     ld +31(ix),a
   8BA0 DD 77 20      [19] 2103     ld +32(ix),a
   8BA3 C3 38 89      [10] 2104     jp PLY_AKM_RT_READEFFECT_RETURN
   8BA6 FE 0F         [ 7] 2105 PLY_AKM_EFFECTREADIFESCAPE: cp #15
   8BA8 D8            [11] 2106     ret c
   8BA9 7E            [ 7] 2107     ld a,(hl)
   8BAA 23            [ 6] 2108     inc hl
   8BAB C9            [10] 2109     ret 
   8BAC                    2110 PLY_AKM_TRACK1_DATA:
   8BAC 00                 2111 PLY_AKM_TRACK1_WAITEMPTYCELL: .db 0
   8BAD 00                 2112 PLY_AKM_TRACK1_TRANSPOSITION: .db 0
   8BAE 00 00              2113 PLY_AKM_TRACK1_PTSTARTTRACK: .dw 0
   8BB0 00 00              2114 PLY_AKM_TRACK1_PTTRACK: .dw 0
   8BB2 00                 2115 PLY_AKM_TRACK1_BASENOTE: .db 0
   8BB3 00                 2116 PLY_AKM_TRACK1_ESCAPENOTE: .db 0
   8BB4 00                 2117 PLY_AKM_TRACK1_ESCAPEINSTRUMENT: .db 0
   8BB5 00                 2118 PLY_AKM_TRACK1_ESCAPEWAIT: .db 0
   8BB6 00 00              2119 PLY_AKM_TRACK1_PTINSTRUMENT: .dw 0
   8BB8 00                 2120 PLY_AKM_TRACK1_INSTRUMENTCURRENTSTEP: .db 0
   8BB9 00                 2121 PLY_AKM_TRACK1_INSTRUMENTSPEED: .db 0
   8BBA 00                 2122 PLY_AKM_TRACK1_TRACKINVERTEDVOLUME: .db 0
   8BBB 00                 2123 PLY_AKM_TRACK1_ISPITCHUPDOWNUSED: .db 0
   8BBC 00 00              2124 PLY_AKM_TRACK1_TRACKPITCHINTEGER: .dw 0
   8BBE 00                 2125 PLY_AKM_TRACK1_TRACKPITCHDECIMAL: .db 0
   8BBF 00 00              2126 PLY_AKM_TRACK1_TRACKPITCHSPEED: .dw 0
   8BC1 00                 2127 PLY_AKM_TRACK1_ISARPEGGIOTABLEUSED: .db 0
   8BC2 00 00              2128 PLY_AKM_TRACK1_PTARPEGGIOTABLE: .dw 0
   8BC4 00                 2129 PLY_AKM_TRACK1_PTARPEGGIOOFFSET: .db 0
   8BC5 00                 2130 PLY_AKM_TRACK1_ARPEGGIOCURRENTSTEP: .db 0
   8BC6 00                 2131 PLY_AKM_TRACK1_ARPEGGIOORIGINALSPEED: .db 0
   8BC7 00                 2132 PLY_AKM_TRACK1_CURRENTARPEGGIOVALUE: .db 0
   8BC8 00                 2133 PLY_AKM_TRACK1_ISPITCHTABLEUSED: .db 0
   8BC9 00 00              2134 PLY_AKM_TRACK1_PTPITCHTABLE: .dw 0
   8BCB 00                 2135 PLY_AKM_TRACK1_PTPITCHOFFSET: .db 0
   8BCC 00                 2136 PLY_AKM_TRACK1_PITCHCURRENTSTEP: .db 0
   8BCD 00                 2137 PLY_AKM_TRACK1_PITCHORIGINALSPEED: .db 0
   8BCE 00 00              2138 PLY_AKM_TRACK1_CURRENTPITCHTABLEVALUE: .dw 0
   8BD0                    2139 PLY_AKM_TRACK1_DATA_END:
   8BD0                    2140 PLY_AKM_TRACK2_DATA:
   8BD0 00                 2141 PLY_AKM_TRACK2_WAITEMPTYCELL: .db 0
   8BD1 00                 2142     .db 0
   8BD2 00                 2143     .db 0
   8BD3 00                 2144     .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 41.
Hexadecimal [16-Bits]



   8BD4 00                 2145 PLY_AKM_TRACK2_PTTRACK: .db 0
   8BD5 00                 2146     .db 0
   8BD6 00                 2147     .db 0
   8BD7 00                 2148 PLY_AKM_TRACK2_ESCAPENOTE: .db 0
   8BD8 00                 2149 PLY_AKM_TRACK2_ESCAPEINSTRUMENT: .db 0
   8BD9 00                 2150 PLY_AKM_TRACK2_ESCAPEWAIT: .db 0
   8BDA 00                 2151 PLY_AKM_TRACK2_PTINSTRUMENT: .db 0
   8BDB 00                 2152     .db 0
   8BDC 00                 2153     .db 0
   8BDD 00                 2154     .db 0
   8BDE 00                 2155     .db 0
   8BDF 00                 2156     .db 0
   8BE0 00                 2157     .db 0
   8BE1 00                 2158     .db 0
   8BE2 00                 2159     .db 0
   8BE3 00                 2160     .db 0
   8BE4 00                 2161     .db 0
   8BE5 00                 2162     .db 0
   8BE6 00                 2163     .db 0
   8BE7 00                 2164     .db 0
   8BE8 00                 2165     .db 0
   8BE9 00                 2166     .db 0
   8BEA 00                 2167     .db 0
   8BEB 00                 2168     .db 0
   8BEC 00                 2169     .db 0
   8BED 00                 2170     .db 0
   8BEE 00                 2171     .db 0
   8BEF 00                 2172     .db 0
   8BF0 00                 2173     .db 0
   8BF1 00                 2174     .db 0
   8BF2 00                 2175     .db 0
   8BF3 00                 2176     .db 0
   8BF4                    2177 PLY_AKM_TRACK2_DATA_END:
   8BF4                    2178 PLY_AKM_TRACK3_DATA:
   8BF4 00                 2179 PLY_AKM_TRACK3_WAITEMPTYCELL: .db 0
   8BF5 00                 2180     .db 0
   8BF6 00                 2181     .db 0
   8BF7 00                 2182     .db 0
   8BF8 00                 2183 PLY_AKM_TRACK3_PTTRACK: .db 0
   8BF9 00                 2184     .db 0
   8BFA 00                 2185     .db 0
   8BFB 00                 2186 PLY_AKM_TRACK3_ESCAPENOTE: .db 0
   8BFC 00                 2187 PLY_AKM_TRACK3_ESCAPEINSTRUMENT: .db 0
   8BFD 00                 2188 PLY_AKM_TRACK3_ESCAPEWAIT: .db 0
   8BFE 00                 2189 PLY_AKM_TRACK3_PTINSTRUMENT: .db 0
   8BFF 00                 2190     .db 0
   8C00 00                 2191     .db 0
   8C01 00                 2192     .db 0
   8C02 00                 2193     .db 0
   8C03 00                 2194     .db 0
   8C04 00                 2195     .db 0
   8C05 00                 2196     .db 0
   8C06 00                 2197     .db 0
   8C07 00                 2198     .db 0
   8C08 00                 2199     .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 42.
Hexadecimal [16-Bits]



   8C09 00                 2200     .db 0
   8C0A 00                 2201     .db 0
   8C0B 00                 2202     .db 0
   8C0C 00                 2203     .db 0
   8C0D 00                 2204     .db 0
   8C0E 00                 2205     .db 0
   8C0F 00                 2206     .db 0
   8C10 00                 2207     .db 0
   8C11 00                 2208     .db 0
   8C12 00                 2209     .db 0
   8C13 00                 2210     .db 0
   8C14 00                 2211     .db 0
   8C15 00                 2212     .db 0
   8C16 00                 2213     .db 0
   8C17 00                 2214     .db 0
   8C18                    2215 PLY_AKM_TRACK3_DATA_END:
   8C18                    2216 PLY_AKM_REGISTERS_RETTABLE:
   8C18 08                 2217 PLY_AKM_TRACK1_REGISTERS: .db 8
   8C19 00                 2218 PLY_AKM_TRACK1_VOLUME: .db 0
   8C1A E5 87              2219     .dw PLY_AKM_SENDPSGREGISTER
   8C1C 00                 2220     .db 0
   8C1D 00                 2221 PLY_AKM_TRACK1_SOFTWAREPERIODLSB: .db 0
   8C1E E5 87              2222     .dw PLY_AKM_SENDPSGREGISTER
   8C20 01                 2223     .db 1
   8C21 00                 2224 PLY_AKM_TRACK1_SOFTWAREPERIODMSB: .db 0
   8C22 E5 87              2225     .dw PLY_AKM_SENDPSGREGISTER
   8C24 09                 2226 PLY_AKM_TRACK2_REGISTERS: .db 9
   8C25 00                 2227 PLY_AKM_TRACK2_VOLUME: .db 0
   8C26 E5 87              2228     .dw PLY_AKM_SENDPSGREGISTER
   8C28 02                 2229     .db 2
   8C29 00                 2230 PLY_AKM_TRACK2_SOFTWAREPERIODLSB: .db 0
   8C2A E5 87              2231     .dw PLY_AKM_SENDPSGREGISTER
   8C2C 03                 2232     .db 3
   8C2D 00                 2233 PLY_AKM_TRACK2_SOFTWAREPERIODMSB: .db 0
   8C2E E5 87              2234     .dw PLY_AKM_SENDPSGREGISTER
   8C30 0A                 2235 PLY_AKM_TRACK3_REGISTERS: .db 10
   8C31 00                 2236 PLY_AKM_TRACK3_VOLUME: .db 0
   8C32 E5 87              2237     .dw PLY_AKM_SENDPSGREGISTER
   8C34 04                 2238     .db 4
   8C35 00                 2239 PLY_AKM_TRACK3_SOFTWAREPERIODLSB: .db 0
   8C36 E5 87              2240     .dw PLY_AKM_SENDPSGREGISTER
   8C38 05                 2241     .db 5
   8C39 00                 2242 PLY_AKM_TRACK3_SOFTWAREPERIODMSB: .db 0
   8C3A E5 87              2243     .dw PLY_AKM_SENDPSGREGISTER
   8C3C 06                 2244     .db 6
   8C3D 00                 2245 PLY_AKM_NOISEREGISTER: .db 0
   8C3E E5 87              2246     .dw PLY_AKM_SENDPSGREGISTER
   8C40 07                 2247     .db 7
   8C41 00                 2248 PLY_AKM_MIXERREGISTER: .db 0
   8C42 E5 87              2249     .dw PLY_AKM_SENDPSGREGISTER
   8C44 0B                 2250     .db 11
   8C45 00                 2251 PLY_AKM_REG11: .db 0
   8C46 E5 87              2252     .dw PLY_AKM_SENDPSGREGISTER
   8C48 0C                 2253     .db 12
   8C49 00                 2254 PLY_AKM_REG12: .db 0
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 43.
Hexadecimal [16-Bits]



   8C4A F5 87              2255     .dw PLY_AKM_SENDPSGREGISTERR13
   8C4C E6 87              2256     .dw PLY_AKM_SENDPSGREGISTERAFTERPOP
   8C4E 04 88              2257     .dw PLY_AKM_SENDPSGREGISTEREND
   8C50 EE 0E              2258 PLY_AKM_PERIODTABLE: .dw 3822
   8C52 18 0E              2259     .dw 3608
   8C54 4D 0D              2260     .dw 3405
   8C56 8E 0C              2261     .dw 3214
   8C58 DA 0B              2262     .dw 3034
   8C5A 2F 0B              2263     .dw 2863
   8C5C 8F 0A              2264     .dw 2703
   8C5E F7 09              2265     .dw 2551
   8C60 68 09              2266     .dw 2408
   8C62 E1 08              2267     .dw 2273
   8C64 61 08              2268     .dw 2145
   8C66 E9 07              2269     .dw 2025
ASxxxx Assembler V02.00 + NoICE + SDCC mods  (Zilog Z80 / Hitachi HD64180), page 44.
Hexadecimal [16-Bits]



                             22 
   8C68                      23 _PLAYER_ARKOS_INITSOUNDEFFECTS::
   8C68 C3 68 85      [10]   24 	jp PLY_AKM_INITSOUNDEFFECTS
                             25 
   8C6B                      26 _PLAYER_ARKOS_PLAYSOUNDEFFECT::	
   8C6B F1            [10]   27 	pop  af          ;; AF = Return address
   8C6C E1            [10]   28 	pop  hl          ;; H Rubbish / L = Sound effect
   8C6D C1            [10]   29 	pop  bc          ;; B = Volume / C = Channel
   8C6E F5            [11]   30 	push af          ;; Save back return address in the stack to fullfill __z88dk_callee convention	
   8C6F 7D            [ 4]   31 	ld   a, l        ;; A = Subsong index	
   8C70 C3 6C 85      [10]   32 	jp   PLY_AKM_PLAYSOUNDEFFECT
                             33 	
   8C73                      34 _PLAYER_ARKOS_STOPSOUNDEFFECTFROMCHANNEL::
   8C73 7D            [ 4]   35 	ld   a, l
   8C74 C3 94 85      [10]   36 	jp   PLY_AKM_STOPSOUNDEFFECTFROMCHANNEL
                             37 	
   8C77                      38 _PLAYER_ARKOS_INIT::
   8C77 F1            [10]   39 	pop  af          ;; AF = Return address
   8C78 E1            [10]   40 	pop  hl          ;; HL = Music address
   8C79 C1            [10]   41 	pop  bc          ;; B Rubbish  / C = Subsong index (>=0)
   8C7A F5            [11]   42 	push af          ;; Save back return address in the stack to fullfill __z88dk_callee convention
   8C7B 79            [ 4]   43 	ld   a, c        ;; A = Subsong index	
   8C7C C3 6D 86      [10]   44 	jp   PLY_AKM_INIT
                             45 	
   8C7F                      46 _PLAYER_ARKOS_STOP::	
   8C7F C3 EB 86      [10]   47 	jp   PLY_AKM_STOP
                             48 	
   8C82                      49 _PLAYER_ARKOS_PLAY::	
   8C82 C3 01 87      [10]   50 	jp   PLY_AKM_PLAY
