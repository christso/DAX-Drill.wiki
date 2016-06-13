##Instructions

###Set up Microsoft Analysis Services (SSAS)

You will need a SSAS 2016 database for using the Dax Drill add-in.

###Set up Excel workbook

You can define what columns you want included in the drill-through action. The "name" node is the alias for the column, and the "expression" node is the DAX expression.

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