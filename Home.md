##Instructions

###Install DAX Drill Add-in

Download the [binaries on GitHub](https://github.com/DG2NTT/DAX-Drill/releases/download/v1.0.0/DAX.Drill.zip). 

Extract the zip file.

Run DG2NTT.DaxDrill-AddIn.xll or DG2NTT.DaxDrill-AddIn64.xll depending on whether you're using 32-bit or 64-bit Excel.

###Set up Microsoft Analysis Services (SSAS)

You will need a SSAS 2016 database for using the Dax Drill add-in.

###Customize Drill-Through Columns

You can define what columns you want included in the drill-through action. The "name" node is the alias for the column, and the "expression" node is the DAX expression.

<img src="./images/xmleditor.png" />


	<?xml version="1.0" encoding="utf-8" ?>
	<table id="Usage" connection_id="localhost Roaming Model" xmlns="http://schemas.microsoft.com/daxdrill">
		<columns>
		   <column>
			  <name>Call Type</name>
			  <expression>Usage[Call Type]</expression>
		   </column>
		   <column>
			  <name>Call Type Description</name>
			  <expression>Usage[Call Type Description]</expression>
		   </column>
		   <column>
			  <name>Gross Billed</name>
			  <expression>Usage[Gross Billed]</expression>
		   </column>
		</columns>
	</table>

###Execute Drill-Through

In the Excel workbook, select a cell on the OLAP pivot table.

Select from the DAX Drill menu, "DrillThrough".

<img src="./images/demo.png" />

A new sheet will be created with the result.

<img src="./images/drillthroughresult.png" />
