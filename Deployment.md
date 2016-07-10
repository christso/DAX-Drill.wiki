##Deployment

You can deploy DAX Drill to end-users without requiring them to install anything. They just need to enable macros either through their default settings or when opening the workbook. To make that possible, you can 

1. extract the DAX Drill binaries to a fileserver that is accessible to end-users
2. copy and paste the VBA code below into the ThisWorkbook class in a workbook that will be using DAX Drill, then change the paths in `xllPaths = Array( * )` to the location of the binaries.

The VBA code will:

* on opening of the workbook, check if the add-in is loaded, and if not, it will load it.
* load either 32-bit or 64-bit depending on which version of Office is installed.
* load either the debug or release version depending on the value of the `IsDebug` preprocessor command.
* load the 2nd path if the 1st path results in an error (this provides some level of redundancy in case one of the servers are down).

*ThisWorkbook VBA:*

    Option Explicit

    #Const IsDebug = False

    Private Sub Workbook_Open()
        RegisterDependencies
    End Sub

    Public Sub RegisterDependencies()
        If AddinMenuExists Then Exit Sub
    
        Dim xllPaths As Variant
    
        #If IsDebug Then
            'edit paths here
            If IsOffice64Bit Then
                xllPaths = Array( _
                "C:\Repo\DaxDrill\bin\Debug\DG2NTT.DaxDrill-AddIn64.xll", _
                "C:\Repo\DaxDrill\bin\Debug\DG2NTT.DaxDrill-AddIn64.xll" _
                )
            Else
                xllPaths = Array( _
                "C:\Repo\DaxDrill\bin\Debug\DG2NTT.DaxDrill-AddIn.xll", _
                "C:\Repo\DaxDrill\bin\Debug\DG2NTT.DaxDrill-AddIn.xll" _
                )
            End If
        #Else
            'edit paths here
            If IsOffice64Bit Then
                xllPaths = Array( _
                "\\server01\Apps\DAX Drill\DG2NTT.DaxDrill-AddIn64.xll" _
                )
            Else
                xllPaths = Array( _
                "\\server01\Apps\DAX Drill\DG2NTT.DaxDrill-AddIn.xll" _
                )
            End If
        #End If
    
        Dim xllPath As Variant
        Dim success As Boolean

        For Each xllPath In xllPaths
            success = Application.RegisterXLL(xllPath)
            If success Then Exit For
        Next
    
        If Not success Then
            MsgBox "Error registering add-in Dax Drill", vbCritical, "Dax Drill"
        End If
    End Sub

    Public Function IsOffice64Bit() As Boolean
        Dim bIs64Bit As Boolean
        #If Win64 Then
            bIs64Bit = True
        #End If
        IsOffice64Bit = bIs64Bit
    End Function

    Public Function AddinMenuExists()
        Dim cbar As Office.CommandBar
        Set cbar = Application.CommandBars("Worksheet Menu Bar")
    
        Dim ctrl As Office.CommandBarControl
    
        On Error Resume Next
        Set ctrl = cbar.Controls("DAX Drill")
        On Error GoTo 0
        If ctrl Is Nothing Then
            AddinMenuExists = False
        Else
            AddinMenuExists = True
        End If
    End Function
