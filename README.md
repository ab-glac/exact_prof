• Codes to reproduce all four figures in Banerjee A, Scherler D. Exact solution for the elevation profile of steady-state glaciers on erodible bedrock (2026) Journal of Glaciology. doi:10.1017/jog.2026.10202

• Fig1-3 is produced using the Mathemantica noteboo: figures.nb

• Fig 4 is produced in gnuplot, using the data file (*.dat). The C-code for producing the file is same as that given in  https://doi.org/10.5880/GFZ.TYLD.2025.001 
• Gnuplot commands for plotting FIG 4:
unse lab; unse arrow; se te pdfcai fontscale 0.5 size 10.00 in, 3.50 \
in; se ou "fig4_r2.pdf";
se multip layout 1, 2
set label 100 "a)" at screen 0.08, 0.92 font "Helvetica-Bold"; \
set label 2 "(z_{max} -- z_{min})" at 8.12, \
4800 rotate by 90 tc rgb "gray50"; set label 1 "L" at 3.9, \
3970 center tc rgb "gray50"; set arrow 1 from 0.1, 3900 to 7.7, \
3900 heads lw 1.5 lc rgb "gray50"; set arrow 2 from 8, 3900 to 8, \
5700 heads lw 1.5 lc rgb "gray50"; a0 = 
 a1 = a2 = 
   0; se key box h 1; se xla "x (km)"; se yla "Elevation (m)"; \
se yti 1000 rot; se mxti 2; se myti 2; \
se border lc rgb "gray50" lw 2 front; show border; 
p[0 : 8.5][3500 : 6500]' ./sli1def0_a9 .6 e - 6 b7 .1 e - 
  3 d2 .12 e - 9 E4 .8 e3k4 .2 e - 6 u8 .9 e - 3. dat' u ($2 - 2) : 
 5 ind 120 w l lw 2 lc 4 t "ELA", '' u ($2 - 2) : 
 4 ind 120 w l lw 2 dt 2 lc 8 t "bed", '' u ($2 - 2) : (a0 = a1, 
   a1 = a2, 
   a2 = 4752 - 
     1.41421*362.1097*
      inverf ((2/pi) ** .5*($2 - 5.99007)/(.3621097/0.114933)), 
   a2/($4 < 
      a2)) ind 120 eve 4 w l lw 3 lc 6 t "surface (theory)", '' u ($2 \
- 2) : (($3 + $4)/($3 > 
       0)) eve 4 ind 120 w p pt 6 ps .5 lc 7 t "surface (modelled)";
unse lab; unse arrow; set label 100 "b)" at screen 0.58, \
0.92 font "Helvetica-Bold"; se key box h 1; se xla "x (km)"; \
se yla "(m/y)"; se yti 0.01; U = 8.9 e - 3; a = 9.6 e - 6; f = 
 1.732 e - 5*3 e4*.25; z = h = s = 0; 
p[: 8.5][0 : 0.055]' ./sli1def0_a9 .6 e - 6 b7 .1 e - 3 d2 .12 e - 
  9 E4 .8 e3k4 .2 e - 6 u8 .9 e - 
  3. dat' u ($2 - 2) : (s = (z - $3 - $4)/120., z = $3 + $4, h = $3, 
   a*f*s ** 4*
    h ** 3/(h > 0)) eve 4 ind 120 w p pt 6 ps .5 ti "erosion rate", 
U lw 2 lc 0 ti "uplift rate";
unse multip; se te qt;
