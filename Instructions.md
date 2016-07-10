##Instructions

###Install DAX Drill Add-in

Download the [binaries on GitHub](https://github.com/DG2NTT/DAX-Drill/releases). 

Extract the zip file.

Run DG2NTT.DaxDrill-AddIn.xll or DG2NTT.DaxDrill-AddIn64.xll depending on whether you're using 32-bit or 64-bit Excel 2013+.

###Set up Microsoft Analysis Services (SSAS) Data Source

You will need a SSAS 2016 database for using the Dax Drill add-in.

You can configure the maximum number of records to be displayed in Excel by setting your workbook connection properties.

![](images/max_olap_records_opt.png)

###XML Editor

You can customize the drill-through behaviour by navigating to DAX Drill > XML Metadata. This will bring up an XML Editor. You can actually use the editor to edit any custom XML embedded in the workbook by selecting another namespace in the combox box.

![](images/xmleditor.png)

The default node is set as the parent node using XPath `x:* `. If you want to edit the XML for a specific node, you can change the XPath to something like `x:*/x:table[@id='RoamingMeasure']` in case you want to avoid inadvertantly changing other nodes.

###Customize Drill-Through Columns

You can define what columns you want included in the drill-through action. The "name" node is the alias for the column, and the "expression" node is the DAX expression.

You can enter any valid DAX column expression in the "expression" node, e.g. `RELATED(MyTable[MyColumn])` will show column "MyColumn" from related table "MyTable". 

    <daxdrill xmlns="http://schemas.microsoft.com/daxdrill">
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
    </daxdrill>

###Customize Drill-Through Table

You can override the drill-through table by adding the **query** node. For example, if the measure is defined in table **Usage** and you want the drill-through to display the **DiscRelease** table, then add `<query>DiscRelease</query>` to the **table** node.

You can alsos specify an expression instead of a table, like in the example below which gives you the corresponding drill-through of a measure that implements a dynamic pattern such as the [Parameter Table](http://www.daxpatterns.com/parameter-table/) pattern.

    <daxdrill xmlns="http://schemas.microsoft.com/daxdrill">
	    <table id="RoamingMeasure" connection_id="localhost Roaming Model" xmlns="http://schemas.microsoft.com/daxdrill">
		    <query>FILTER
    (
	    UNION (
		    SELECTCOLUMNS (
			    DiscRelease,
			    "Roaming Measure", "Discount Release",
			    "Accrual Period", DiscRelease[Accrual Period],
			    "TAP Code", DiscRelease[TAP Code],
			    "Amount Aud", DiscRelease[Net Release Aud]
		    ),
		    SELECTCOLUMNS (
			    Usage,
			    "Roaming Measure", "Discount Accrual",
			    "Accrual Period", Usage[Usage Date],
			    "TAP Code", Usage[Their PMN TADIG Code],
			    "Amount Aud", Usage[Discount]		
		    )
	    ),
	    IF ( HASONEVALUE ( RoamingMeasure[Roaming Measure] ),
		    [Roaming Measure] = VALUES ( RoamingMeasure[Roaming Measure] ),
		    TRUE()
	    )
    )
		    </query>
	    </table>
    </daxdrill>

###Execute Drill-Through

In the Excel workbook, select a cell on the OLAP pivot table.

Select from the DAX Drill menu, "DrillThrough", or simply double-click in the pivot table's data area.

![](images/demo.png)

A new sheet will be created with the result.

![](images/drillthroughresult.png)

###Execute Drill-Through with Multiple Selections in Pivot Filter

DAX Drill supports drill-through even when multip;e items are selected in a pivot filter. We can use an example - assume that you have a "Call Type" column in the page filter of your pivot table. You select 3 items in the list: 

![](images/pagemultiselect.png)

If you perform the drill-through without DAX Drill, you will get the below error:

![](images/excel_total_drillthrough_error.png)

If you use DAX Drill, it will generate the DAX query below:

    EVALUATE CALCULATETABLE ( 
        SELECTCOLUMNS ( TOPN ( 99999, Usage ), 
            "Call Type", Usage[Call Type],
            "Call Type Description", Usage[Call Type Description],
            "Gross Billed", Usage[Gross Billed] 
        ),
        UsageDate[Usage_Year] = 2014,
        UsageDate[Usage_MonthAbbrev] = "Aug",
        Usage[Country] = "U.S.A.",
        Usage[Call Type] = "GPRS" || Usage[Call Type] = "MOC" || Usage[Call Type] = "SMS-MT" 
    )


Although DAX Drill supports multiple pivot filter item selections (for page fields only), you want to avoid doing this because it will slow down the drill-through action signficantly.
You should ensure that "Select Multiple Items" is unchecked where possible, even if you have "All" items selected.

If you need to apply multiple selections for row or column field items, you should drag them to your page area. There are no plans to implement multiple selections for non-page field items.

###DAX Query Generation

You can inspect DAX commands generated by the add-in by selecting the menu item DAX Drill > DAX Query