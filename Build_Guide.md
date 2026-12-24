# Apple CEO Dashboard: build guide

## Build order
1. **Source_Data**: paste the CSV. Arrange columns as below, then fill formulas down rows 2:1501.
2. **Targets_Assumptions**: enter the inputs (A4:C8, A10:B15, A17:B22, A24:B29, product map from A31).
3. **Define names** (Formulas > Name Manager) from the table below.
4. **Pivot_Engine**: select Source_Data!A1:U1501 > Insert > PivotTable at A4 (`pvt_Line`, Rows = Product_Line, Values = Sum of Revenue). Copy it and paste at D4, G4, J4, then change Rows to Region, Fiscal_Quarter, Channel and name them `pvt_Region`, `pvt_Quarter`, `pvt_Channel`. Copying keeps one shared PivotCache.
5. **Slicers**: click a pivot > PivotTable Analyze > Insert Slicer (Fiscal_Quarter, Product_Line, Region). Right-click each > Report Connections > tick all four pivots. Cut and paste onto CEO_Dashboard at B2:G7, J2:O7, R2:X7.
6. **Dashboard_Calc**: enter the formulas listed below. The pivots act as the record of what is selected; V and W in Source_Data turn that into row flags that SUMIFS can use.
7. **CEO_Dashboard**: hide gridlines, zoom 70%, columns B:Y width 10.7, cards in rows 9:11, charts and callouts.
8. **Audit_TieOut**: enter the checks. B3 must read PASS.

## Design specs
- Canvas #F8F9FA, cards #FFFFFF with #E5E7EB borders, text #111827, accent #0071E3. Arial throughout.
- Badges: conditional format "text begins with ▲" (fill #DCFCE7, font #166534) and "▼" (fill #FEE2E2, font #991B1B).
- Inputs: blue font on pale yellow.

## Charts (no gridlines, 11 pt bold title)
| Chart | Anchor | Data (Dashboard_Calc) | Format |
|---|---|---|---|
| Monthly actual vs target (line) | B13, 900x290 px | A25:A36; B25:B36, C25:C36 | Actual #0071E3 solid 2.25 pt; target #6B7280 dashed; legend bottom |
| Revenue by line (stacked column) | N13, 900x290 px | A4:A7; G4:J7 | #0071E3, #111827, #6B7280, #9CC7F5; gap 60%; legend bottom |
| Margin by line and tier (bar) | B28, 600x280 px | A46:A53; B46:B53 | #0071E3; labels 0.0%; reverse category order; value axis hidden, min 0 |
| Revenue by region (bar) | J28, 600x280 px | A57:A60; B57:B60 | Same as above, labels #,##0 |

For each chart: Select Data > Hidden and Empty Cells > Show data in hidden rows and columns. Unselected months return #N/A on purpose, which leaves them off the trend line.

## Updating data
Paste new rows, extend the formulas and every `src_` name, change the PivotTable source, then Data > Refresh All. New products need a row in the product map (extend `map_Product`, `map_Line`, `map_Tier`). The quarter layout assumes four quarters and one calendar year of months, so a second year needs extra quarter rows and a year condition on the monthly SUMIFS.

## Named ranges
| Name | Refers to |
|---|---|
| cfg_Cur | Targets_Assumptions!$B$25 |
| cfg_Div | Targets_Assumptions!$B$28 |
| cfg_FX | Targets_Assumptions!$B$26 |
| cfg_FYStart | Targets_Assumptions!$B$29 |
| cfg_Units | Targets_Assumptions!$B$27 |
| map_Line | Targets_Assumptions!$B$32:$B$43 |
| map_Product | Targets_Assumptions!$A$32:$A$43 |
| map_Tier | Targets_Assumptions!$C$32:$C$43 |
| mix_Line | Targets_Assumptions!$B$11:$B$14 |
| mix_LineKey | Targets_Assumptions!$A$11:$A$14 |
| mix_Region | Targets_Assumptions!$B$18:$B$21 |
| mix_RegionKey | Targets_Assumptions!$A$18:$A$21 |
| sel_Lines | Pivot_Engine!$A$5:$A$8 |
| sel_Quarters | Pivot_Engine!$G$5:$G$8 |
| sel_Regions | Pivot_Engine!$D$5:$D$8 |
| src_COGS | Source_Data!$I$2:$I$1501 |
| src_Category | Source_Data!$P$2:$P$1501 |
| src_Channel | Source_Data!$F$2:$F$1501 |
| src_Country | Source_Data!$N$2:$N$1501 |
| src_Customer_Segment | Source_Data!$Q$2:$Q$1501 |
| src_Date | Source_Data!$A$2:$A$1501 |
| src_Discount_Pct | Source_Data!$T$2:$T$1501 |
| src_Fiscal_Quarter | Source_Data!$B$2:$B$1501 |
| src_Gross_Profit | Source_Data!$J$2:$J$1501 |
| src_In_LineRegion | Source_Data!$V$2:$V$1501 |
| src_In_Selection | Source_Data!$W$2:$W$1501 |
| src_Model_Tier | Source_Data!$E$2:$E$1501 |
| src_Month_Label | Source_Data!$L$2:$L$1501 |
| src_Order_ID | Source_Data!$M$2:$M$1501 |
| src_Product | Source_Data!$O$2:$O$1501 |
| src_Product_Line | Source_Data!$D$2:$D$1501 |
| src_Region | Source_Data!$C$2:$C$1501 |
| src_Returned | Source_Data!$U$2:$U$1501 |
| src_Revenue | Source_Data!$H$2:$H$1501 |
| src_Target_Revenue | Source_Data!$K$2:$K$1501 |
| src_Unit_Cost_USD | Source_Data!$S$2:$S$1501 |
| src_Unit_Price_USD | Source_Data!$R$2:$R$1501 |
| src_Units_Sold | Source_Data!$G$2:$G$1501 |
| tgt_GM | Targets_Assumptions!$C$5:$C$8 |
| tgt_Quarter | Targets_Assumptions!$A$5:$A$8 |
| tgt_Revenue | Targets_Assumptions!$B$5:$B$8 |

## Source_Data row 2 formulas (fill down)
```
B2: ="FY"&TEXT(MOD(YEAR(A2)+(MONTH(A2)>=cfg_FYStart),100),"00")&"-Q"&(INT(MOD(MONTH(A2)-cfg_FYStart,12)/3)+1)
D2: =INDEX(map_Line,MATCH(O2,map_Product,0))
E2: =INDEX(map_Tier,MATCH(O2,map_Product,0))
J2: =H2-I2
K2: =INDEX(tgt_Revenue,MATCH(B2,tgt_Quarter,0))*INDEX(mix_Line,MATCH(D2,mix_LineKey,0))*INDEX(mix_Region,MATCH(C2,mix_RegionKey,0))/COUNTIFS($B$2:$B$1501,B2,$D$2:$D$1501,D2,$C$2:$C$1501,C2)
L2: =TEXT(A2,"mmm")
V2: =IF(AND(COUNTIF(sel_Lines,D2)>0,COUNTIF(sel_Regions,C2)>0),1,0)
W2: =V2*IF(COUNTIF(sel_Quarters,B2)>0,1,0)
```

## Targets_Assumptions formulas
```
B15: =SUM(B11:B14)
B22: =SUM(B18:B21)
B28: =IF(B27="Millions",1000000,IF(B27="Thousands",1000,1))
```

## Dashboard_Calc: quarters (rows 4:7) and KPIs
```
A4: =INDEX(tgt_Quarter,1)
B4: =IF(COUNTIF(sel_Quarters,A4)>0,1,0)
C4: =INDEX(tgt_Revenue,1)*SUMPRODUCT(mix_Line,COUNTIF(sel_Lines,mix_LineKey))*SUMPRODUCT(mix_Region,COUNTIF(sel_Regions,mix_RegionKey))
D4: =SUMIFS(src_Revenue,src_Fiscal_Quarter,A4,src_In_LineRegion,1)
F4: 1
G4: =B4*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A4,src_Product_Line,"iPhone",src_In_LineRegion,1)*cfg_FX/cfg_Div
H4: =B4*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A4,src_Product_Line,"Mac",src_In_LineRegion,1)*cfg_FX/cfg_Div
I4: =B4*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A4,src_Product_Line,"iPad",src_In_LineRegion,1)*cfg_FX/cfg_Div
J4: =B4*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A4,src_Product_Line,"Wearables_Home_Accessories",src_In_LineRegion,1)*cfg_FX/cfg_Div
A5: =INDEX(tgt_Quarter,2)
B5: =IF(COUNTIF(sel_Quarters,A5)>0,1,0)
C5: =INDEX(tgt_Revenue,2)*SUMPRODUCT(mix_Line,COUNTIF(sel_Lines,mix_LineKey))*SUMPRODUCT(mix_Region,COUNTIF(sel_Regions,mix_RegionKey))
D5: =SUMIFS(src_Revenue,src_Fiscal_Quarter,A5,src_In_LineRegion,1)
E5: =D4
F5: 2
G5: =B5*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A5,src_Product_Line,"iPhone",src_In_LineRegion,1)*cfg_FX/cfg_Div
H5: =B5*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A5,src_Product_Line,"Mac",src_In_LineRegion,1)*cfg_FX/cfg_Div
I5: =B5*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A5,src_Product_Line,"iPad",src_In_LineRegion,1)*cfg_FX/cfg_Div
J5: =B5*SUMIFS(src_Revenue,src_Fiscal_Quarter,$A5,src_Product_Line,"Wearables_Home_Accessories",src_In_LineRegion,1)*cfg_FX/cfg_Div
B10: =SUMIFS(src_Revenue,src_In_Selection,1)
B11: =SUMIFS(src_Gross_Profit,src_In_Selection,1)
B12: =IF(B10=0,0,B11/B10)
B13: =SUMIFS(src_Units_Sold,src_In_Selection,1)
B14: =COUNTIFS(src_In_Selection,1)
B15: =SUMPRODUCT(B4:B7,C4:C7)
B16: =IF(B15=0,0,B10/B15)
B17: =MAX(IF(B4=1,1,0),IF(B5=1,2,0),IF(B6=1,3,0),IF(B7=1,4,0))
B18: =IF(B17<2,"n/a",IFERROR(INDEX(D4:D7,B17)/INDEX(D4:D7,B17-1)-1,"n/a"))
B19: n/a
B20: =IF(B10=0,0,SUMPRODUCT(B4:B7,D4:D7,tgt_GM)/B10)
B21: =B10-B15
B22: =IF(B10=0,0,SUMIFS(src_Revenue,src_In_Selection,1,src_Returned,"Yes")/B10)
```
A10:A22 hold the KPI labels. Rows 6:7 repeat row 5 for quarters 3 and 4.

## Dashboard_Calc: chart and callout blocks (first row of each, fill down)
```
A25: Jan
B25: =IF(INDEX($B$4:$B$7,1)=1,SUMIFS(src_Revenue,src_Month_Label,A25,src_In_Selection,1)*cfg_FX/cfg_Div,NA())
C25: =IF(INDEX($B$4:$B$7,1)=1,INDEX($C$4:$C$7,1)/3*cfg_FX/cfg_Div,NA())
D25: =INDEX(tgt_Quarter,1)
B39: =SUMIFS(src_Revenue,src_Product_Line,A39,src_In_Selection,1)
C39: =IF($B$17<1,0,SUMIFS(src_Revenue,src_Product_Line,A39,src_Fiscal_Quarter,INDEX($A$4:$A$7,$B$17),src_In_LineRegion,1))
D39: =IF($B$17<2,0,SUMIFS(src_Revenue,src_Product_Line,A39,src_Fiscal_Quarter,INDEX($A$4:$A$7,$B$17-1),src_In_LineRegion,1))
E39: =IF(AND($B$17>=2,COUNTIF(sel_Lines,A39)>0),C39-D39,"")
F39: =SUMIFS(src_Target_Revenue,src_Product_Line,A39,src_In_Selection,1)
G39: =B39-F39
B46: =IF(C46=0,0,D46/C46)
C46: =SUMIFS(src_Revenue,src_Product_Line,F46,src_Model_Tier,G46,src_In_Selection,1)
D46: =SUMIFS(src_Gross_Profit,src_Product_Line,F46,src_Model_Tier,G46,src_In_Selection,1)
E46: =IF(C46=0,9,B46+ROW()/10^9)
B57: =C57*cfg_FX/cfg_Div
C57: =SUMIFS(src_Revenue,src_Region,A57,src_In_Selection,1)
D57: =SUMIFS(src_Target_Revenue,src_Region,A57,src_In_Selection,1)
E57: =IF(COUNTIF(sel_Regions,A57)>0,C57-D57,"")
```
Row labels: A39:A42 product lines; F46:G53 line and tier pairs; A57:A60 regions.

## CEO_Dashboard cards and callouts
```
N1: =cfg_Cur&" · "&cfg_Units&" · targets are illustrative placeholders · audit: "&Audit_TieOut!$B$3
B10: =Dashboard_Calc!$B$10*cfg_FX/cfg_Div
F10: =Dashboard_Calc!$B$18
J10: =Dashboard_Calc!$B$19
N10: =Dashboard_Calc!$B$12
R10: =Dashboard_Calc!$B$13
V10: =Dashboard_Calc!$B$16
B11: =IF(Dashboard_Calc!$B$21>=0,"▲ ","▼ ")&TEXT(ABS(Dashboard_Calc!$B$21)*cfg_FX/cfg_Div,"#,##0.0")&" vs target"
F11: =IF(ISNUMBER(Dashboard_Calc!$B$18),IF(Dashboard_Calc!$B$18>=0,"▲ ","▼ ")&INDEX(tgt_Quarter,Dashboard_Calc!$B$17)&" vs prior","No prior quarter")
J11: No prior-year data
N11: =IF(Dashboard_Calc!$B$12>=Dashboard_Calc!$B$20,"▲ ","▼ ")&TEXT(ABS(Dashboard_Calc!$B$12-Dashboard_Calc!$B$20)*100,"0.0")&" pts vs goal"
R11: =TEXT(Dashboard_Calc!$B$14,"#,##0")&" orders"
V11: =IF(Dashboard_Calc!$B$16>=1,"▲ On or above target","▼ Below target")
R29: =IF(COUNT(Dashboard_Calc!$E$39:$E$42)=0,"Growth driver: select a quarter that has a prior quarter.","Top growth driver: "&INDEX(Dashboard_Calc!$A$39:$A$42,MATCH(MAX(Dashboard_Calc!$E$39:$E$42),Dashboard_Calc!$E$39:$E$42,0))&", "&TEXT(MAX(Dashboard_Calc!$E$39:$E$42)*cfg_FX/cfg_Div,"+#,##0.0;-#,##0.0")&" QoQ in "&INDEX(tgt_Quarter,Dashboard_Calc!$B$17)&IF(MAX(Dashboard_Calc!$E$39:$E$42)<0," (smallest decline; every line fell).","."))
R32: ="Margin drag: "&INDEX(Dashboard_Calc!$A$46:$A$53,MATCH(MIN(Dashboard_Calc!$E$46:$E$53),Dashboard_Calc!$E$46:$E$53,0))&" at "&TEXT(INDEX(Dashboard_Calc!$B$46:$B$53,MATCH(MIN(Dashboard_Calc!$E$46:$E$53),Dashboard_Calc!$E$46:$E$53,0)),"0.0%")&" vs "&TEXT(Dashboard_Calc!$B$12,"0.0%")&" overall."
R35: ="Target gap: "&TEXT(Dashboard_Calc!$B$21*cfg_FX/cfg_Div,"+#,##0.0;-#,##0.0")&". Weakest region: "&INDEX(Dashboard_Calc!$A$57:$A$60,MATCH(MIN(Dashboard_Calc!$E$57:$E$60),Dashboard_Calc!$E$57:$E$60,0))&" ("&TEXT(MIN(Dashboard_Calc!$E$57:$E$60)*cfg_FX/cfg_Div,"+#,##0.0;-#,##0.0")&")."
R38: ="Returns: "&TEXT(Dashboard_Calc!$B$22,"0.0%")&" of selected revenue is flagged Returned and is still included above."
```

## Audit_TieOut (E column repeats the E6 pattern)
```
B3: =IF(COUNTIF(E6:E21,"PASS")=16,"PASS","FAIL")
A6: Total revenue (display units)
B6: =CEO_Dashboard!B10
C6: =SUMPRODUCT((COUNTIF(sel_Quarters,src_Fiscal_Quarter)>0)*(COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0),src_Revenue)*cfg_FX/cfg_Div
D6: =IF(ISNUMBER(B6),B6-C6,0)
E6: =IF(IF(ISNUMBER(B6),ABS(D6)<0.01,B6=C6),"PASS","FAIL")
A7: QoQ growth %
B7: =CEO_Dashboard!F10
C7: =IF(Dashboard_Calc!$B$17<2,"n/a",SUMPRODUCT((COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0)*(src_Fiscal_Quarter=INDEX(tgt_Quarter,Dashboard_Calc!$B$17-0)),src_Revenue)/SUMPRODUCT((COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0)*(src_Fiscal_Quarter=INDEX(tgt_Quarter,Dashboard_Calc!$B$17-1)),src_Revenue)-1)
D7: =IF(ISNUMBER(B7),B7-C7,0)
A8: YoY growth %
B8: =CEO_Dashboard!J10
C8: n/a
D8: =IF(ISNUMBER(B8),B8-C8,0)
A9: Gross margin %
B9: =CEO_Dashboard!N10
C9: =SUMPRODUCT((COUNTIF(sel_Quarters,src_Fiscal_Quarter)>0)*(COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0),src_Revenue-src_COGS)/SUMPRODUCT((COUNTIF(sel_Quarters,src_Fiscal_Quarter)>0)*(COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0),src_Revenue)
D9: =IF(ISNUMBER(B9),B9-C9,0)
A10: Units sold
B10: =CEO_Dashboard!R10
C10: =SUMPRODUCT((COUNTIF(sel_Quarters,src_Fiscal_Quarter)>0)*(COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0),src_Units_Sold)
D10: =IF(ISNUMBER(B10),B10-C10,0)
A11: % to target
B11: =CEO_Dashboard!V10
C11: =SUMPRODUCT((COUNTIF(sel_Quarters,src_Fiscal_Quarter)>0)*(COUNTIF(sel_Lines,src_Product_Line)>0)*(COUNTIF(sel_Regions,src_Region)>0),src_Revenue)/(SUMPRODUCT(tgt_Revenue,COUNTIF(sel_Quarters,tgt_Quarter))*SUMPRODUCT(mix_Line,COUNTIF(sel_Lines,mix_LineKey))*SUMPRODUCT(mix_Region,COUNTIF(sel_Regions,mix_RegionKey)))
D11: =IF(ISNUMBER(B11),B11-C11,0)
A12: PivotTable total = card (USD)
B12: =Dashboard_Calc!B10
C12: =GETPIVOTDATA("Sum of Revenue",Pivot_Engine!$A$4)
D12: =IF(ISNUMBER(B12),B12-C12,0)
A13: Trend chart total = card
B13: =CEO_Dashboard!B10
C13: =SUMIF(Dashboard_Calc!B25:B36,">0")
D13: =IF(ISNUMBER(B13),B13-C13,0)
A14: Stacked chart total = card
B14: =CEO_Dashboard!B10
C14: =SUM(Dashboard_Calc!G4:J7)
D14: =IF(ISNUMBER(B14),B14-C14,0)
A15: Regional chart total = card
B15: =CEO_Dashboard!B10
C15: =SUM(Dashboard_Calc!B57:B60)
D15: =IF(ISNUMBER(B15),B15-C15,0)
A16: Line/tier gross profit total (USD)
B16: =Dashboard_Calc!B11
C16: =SUM(Dashboard_Calc!D46:D53)
D16: =IF(ISNUMBER(B16),B16-C16,0)
A17: All-row revenue = uploaded CSV control
B17: 5004982.1
C17: =SUM(src_Revenue)
D17: =IF(ISNUMBER(B17),B17-C17,0)
A18: All-row row count = CSV control
B18: 1500
C18: =COUNTA(src_Order_ID)
D18: =IF(ISNUMBER(B18),B18-C18,0)
A19: Row targets = quarterly targets
B19: =SUM(tgt_Revenue)
C19: =SUM(src_Target_Revenue)
D19: =IF(ISNUMBER(B19),B19-C19,0)
A20: Product-line mix totals 100%
B20: 1
C20: =SUM(mix_Line)
D20: =IF(ISNUMBER(B20),B20-C20,0)
A21: Region mix totals 100%
B21: 1
C21: =SUM(mix_Region)
D21: =IF(ISNUMBER(B21),B21-C21,0)
D6: =IF(ISNUMBER(B6),B6-C6,0)
```

Lookups use INDEX/MATCH, which works in every Excel version. In Microsoft 365 you can swap in XLOOKUP. No macros are used.