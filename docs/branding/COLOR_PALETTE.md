# Color proposal | sRGB

Use violet 600 as primary, plum 950 for dark sections and neutral 950 for reading. Coral 400, warning 300 and success 400 double as decorative accents. They carry no semantic meaning outside a labeled status.

## Primitive ramps

Step | Primary | Secondary | Neutral | Success | Warning | Error | Information
---|---|---|---|---|---|---|---
50 | #F5F3FF | #FFF5EF | #FCFBFF | #EDFCF6 | #FFFAEA | #FFF2F4 | #F0F6FF
100 | #EDE8FF | #FFE7DA | #F5F3FA | #D5F7EA | #FFF1C2 | #FFE2E7 | #DBEAFF
200 | #DCD1FF | #FFD0B8 | #E8E5EF | #A9EED6 | #FFE393 | #FFC6D0 | #BBD8FF
300 | #C3ADFF | #FFA783 | #D5D0E1 | #70DFBC | #FFCC55 | #FF9AAD | #8EC0FF
400 | #A180FF | #FF8055 | #B0A9C3 | #40C9A2 | #FAB535 | #F96983 | #5E9DFF
500 | #875DF2 | #EF6033 | #827A96 | #1BAC86 | #EA9711 | #E9365B | #3878ED
600 | #7041E6 | #D34519 | #655E78 | #078464 | #C67105 | #D41A42 | #215FCB
700 | #5D30CB | #B23211 | #514961 | #006B50 | #954C00 | #B31136 | #174BA8
800 | #49229F | #912A11 | #393149 | #085540 | #793B07 | #921030 | #183D86
900 | #351975 | #762513 | #292039 | #0C4536 | #60300A | #750F29 | #193668
950 | #211044 | #401406 | #170D30 | #062E27 | #431D03 | #49071C | #102146

## Semantic scales

Role | Value | Role | Value | Role | Value
---|---|---|---|---|---
Background/Canvas | #FFFFFF | Background/Wash | #F5F3FF | Background/Inverse | #211044
Surface/Base | #FFFFFF | Surface/Tint | #EDE8FF | Surface/Raised dark | #351975
Border/Subtle | #D5D0E1 | Border/Control | #827A96 | Border/Strong | #170D30
Text/Main | #170D30 | Text/Muted | #514961 | Text/Inverse | #FFFFFF
Disabled/Surface | #E8E5EF | Disabled/Border | #D5D0E1 | Disabled/Text | #655E78
Hover/Soft | #EDE8FF | Hover/Action | #5D30CB | Hover/Dark | #351975
Active/Soft | #DCD1FF | Active/Action | #49229F | Active/Dark | #211044
Focus/Gap | #FFFFFF | Focus/Light surface | #49229F | Focus/Dark surface | #FFCC55

Use Border/Subtle for nonessential separators only. Control boundaries use Border/Control or stronger. Use the light focus gap on violet and a sun ring on dark surfaces. Inverse text pairs with plum. Hover and active soft are tinted backgrounds for dark content. Disabled actions remain labeled.

## Calculated contrast

Foreground | Background | Ratio | Intended use
---|---|---|---
#170D30 | #F5F3FF | 16.84∶1 | Body
#514961 | #F5F3FF | 7.73∶1 | Secondary
#FFFFFF | #7041E6 | 5.85∶1 | Primary action
#FFFFFF | #5D30CB | 7.63∶1 | Hover
#FFFFFF | #49229F | 10.43∶1 | Pressed
#170D30 | #FF8055 | 7.45∶1 | Coral
#170D30 | #FFCC55 | 12.33∶1 | Sun
#170D30 | #40C9A2 | 8.88∶1 | Mint
#FFFFFF | #211044 | 17.18∶1 | Inverse
#827A96 | #F5F3FF | 3.70∶1 | Control boundary only
#49229F | #F5F3FF | 9.51∶1 | Focus on light
#FFCC55 | #211044 | 11.47∶1 | Focus on dark
#006B50 | #EDFCF6 | 6.17∶1 | Success
#954C00 | #FFFAEA | 6.07∶1 | Warning
#B31136 | #FFF2F4 | 6.31∶1 | Error
#174BA8 | #F0F6FF | 7.41∶1 | Information
#655E78 | #E8E5EF | 4.93∶1 | Disabled

Calculated from linearized sRGB relative luminance, with 0.05 added to each value before division. See [accessibility](../design-system/ACCESSIBILITY.md).
