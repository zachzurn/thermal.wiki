 ✅ = Parsing implemented     
 ❌ = No current plan to implement  
 🗒️ = Work in progress 


| Command           | Description                                                                                            | Category         | Impl |
|-------------------|--------------------------------------------------------------------------------------------------------|------------------|------|
| HT                | Horizontal tab                                                                                         | Print Position   | ✅    |
| LF                | Print and line feed                                                                                    | Print            | ✅    |
| FF (in Page mode) | Print and return to Standard mode (in Page mode)                                                       | Print            | ✅    |
| CR                | Print and carriage return                                                                              | Print            | ✅    |
| DLE EOT           | Transmit real-time status                                                                              | Status           |      |
| DLE ENQ           | Send real-time request to printer                                                                      | Miscellaneous    |      |
| DLE DC4 (fn=1)    | Generate pulse in real-time                                                                            | Miscellaneous    |      |
| DLE DC4 (fn=2)    | Execute power-off sequence                                                                             | Miscellaneous    |      |
| DLE DC4 (fn=3)    | Sound buzzer in real-time                                                                              | Miscellaneous    |      |
| DLE DC4 (fn=7)    | Transmit specified status in real time                                                                 | Miscellaneous    |      |
| DLE DC4 (fn=8)    | Clear buffer(s)                                                                                        | Miscellaneous    |      |
| CAN               | Cancel print data in Page mode                                                                         | Character        | ✅    |
| ESC FF            | Print data in Page mode                                                                                | Print            |      |
| ESC SP            | Set right-side character spacing                                                                       | Character        |      |
| ESC !             | Select print mode(s)                                                                                   | Character        | ✅    |
| ESC $             | Set absolute print position                                                                            | Print Position   | ✅    |
| ESC %             | Select/cancel user-defined character set                                                               | Character        |      |
| ESC &             | Define user-defined characters                                                                         | Character        |      |
| ESC ( A           | Control beeper tones                                                                                   | Miscellaneous    |      |
| ESC ( A           | Beep the buzzer                                                                                        | Miscellaneous    |      |
| ESC ( A           | Model specific buzzer control (fn=97)                                                                  | Miscellaneous    |      |
| ESC ( A           | Model specific buzzer control (fn=98)                                                                  | Miscellaneous    |      |
| ESC ( A           | Model specific buzzer control (fn=99)                                                                  | Miscellaneous    |      |
| ESC ( Y           | Specify batch print                                                                                    | Miscellaneous    |      |
| ESC *             | Select bit-image mode                                                                                  | Bit Image        | ✅    |
| ESC -             | Turn underline mode on/off                                                                             | Character        | ✅    |
| ESC 2             | Select default line spacing                                                                            | Line Spacing     | ✅    |
| ESC 3             | Set line spacing                                                                                       | Line Spacing     | ✅    |
| ESC               | Return home                                                                                            | Mech. Control    |      |
| ESC =             | Select peripheral device                                                                               | Miscellaneous    |      |
| ESC ?             | Cancel user-defined characters                                                                         | Character        |      |
| ESC @             | Initialize printer                                                                                     | Miscellaneous    | ✅    |
| ESC D             | Set horizontal tab positions                                                                           | Print Position   |      |
| ESC E             | Turn emphasized mode on/off                                                                            | Character        | ✅    |
| ESC G             | Turn double-strike mode on/off                                                                         | Character        | ✅    |
| ESC J             | Print and feed paper                                                                                   | Print            | ✅    |
| ESC K             | Print and reverse feed                                                                                 | Print            | ✅    |
| ESC L             | Select Page mode                                                                                       | Miscellaneous    |      |
| ESC M             | Select character font                                                                                  | Character        | ✅    |
| ESC R             | Select an international character set                                                                  | Character        |      |
| ESC S             | Select Standard mode                                                                                   | Miscellaneous    |      |
| ESC T             | Select print direction in Page mode                                                                    | Print Position   |      |
| ESC U             | Turn unidirectional print mode on/off                                                                  | Mech. Control    |      |
| ESC V             | Turn 90° clockwise rotation mode on/off                                                                | Character        |      |
| ESC W             | Set print area in Page mode                                                                            | Print Position   |      |
| ESC \             | Set relative print position                                                                            | Print Position   |      |
| ESC a             | Select justification                                                                                   | Print Position   | ✅    |
| ESC c 3           | Select paper sensor(s) to output paper-end signals                                                     | Paper Sensor     |      |
| ESC c 4           | Select paper sensor(s) to stop printing                                                                | Paper Sensor     |      |
| ESC c 5           | Enable/disable panel buttons                                                                           | Panel Button     |      |
| ESC d             | Print and feed n lines                                                                                 | Print            | ✅    |
| ESC e             | Print and reverse feed n lines                                                                         | Print            | ✅    |
| ESC i(∗)          | Partial cut (one point left uncut)                                                                     | Mech. Control    | ❌    |
| ESC m(∗)          | Partial cut (three points left uncut)                                                                  | Mech. Control    | ❌    |
| ESC p             | Generate pulse                                                                                         | Miscellaneous    | ✅    |
| ESC r             | Select print color                                                                                     | Character        | ✅    |
| ESC t             | Select character code table                                                                            | Character        | ✅    |
| ESC u(∗)          | Transmit peripheral device status                                                                      | Status           | ❌    |
| ESC v(∗)          | Transmit paper sensor status                                                                           | Status           | ❌    |
| ESC {             | Turn upside-down print mode on/off                                                                     | Character        | ✅    |
| FS !              | Select print mode(s) for Kanji characters                                                              | Kanji            |      |
| FS &              | Select Kanji character mode                                                                            | Kanji            |      |
| FS ( A            | Select Kanji character style(s)                                                                        | Kanji            |      |
| FS ( A            | Select Kanji character font                                                                            | Kanji            |      |
| FS ( C            | Select code conversion method                                                                          | Character        |      |
| FS ( C            | Select character encode system                                                                         | Character        |      |
| FS ( C            | Set font priority                                                                                      | Character        |      |
| FS ( E            | Group of commands for receipt enhancement control                                                      | Miscellaneous    |      |
| FS ( E            | Cancel set values for top/bottom logo printing                                                         | Miscellaneous    |      |
| FS ( E            | Transmit set values for top/bottom logo printing                                                       | Miscellaneous    |      |
| FS ( E            | Set top logo printing                                                                                  | Miscellaneous    |      |
| FS ( E            | Set bottom logo printing                                                                               | Miscellaneous    |      |
| FS ( E            | Make extended settings for top/bottom logo printing                                                    | Miscellaneous    |      |
| FS ( E            | Enable/disable top/bottom logo printing                                                                | Miscellaneous    |      |
| FS ( L            | Select label and black mark control function(s)                                                        | Printing Paper   |      |
| FS ( L            | Paper layout setting                                                                                   | Printing Paper   |      |
| FS ( L            | Paper layout information transmission                                                                  | Printing Paper   |      |
| FS ( L            | Transmit the positioning information                                                                   | Printing Paper   |      |
| FS ( L            | Feed paper to the label peeling position                                                               | Printing Paper   |      |
| FS ( L            | Feed paper to the cutting position                                                                     | Printing Paper   |      |
| FS ( L            | Feed paper to the print starting position                                                              | Printing Paper   |      |
| FS ( L            | Paper layout error special margin setting                                                              | Printing Paper   |      |
| FS ( e            | Enable/disable Automatic Status Back (ASB) for optional functions (extended status)                    | Status           |      |
| FS -              | Turn underline mode on/off for Kanji characters                                                        | Kanji            |      |
| FS .              | Cancel Kanji character mode                                                                            | Kanji            |      |
| FS 2              | Define user-defined Kanji characters                                                                   | Kanji            |      |
| FS ?              | Cancel user-defined Kanji characters                                                                   | Kanji            |      |
| FS C              | Select Kanji character code system                                                                     | Kanji            |      |
| FS S              | Set Kanji character spacing                                                                            | Kanji            |      |
| FS W              | Turn quadruple-size mode on/off for Kanji characters                                                   | Kanji            |      |
| FS g 1(∗)         | Write to NV user memory                                                                                | Customize        | ❌    |
| FS g 2(∗)         | Read from NV user memory                                                                               | Customize        | ❌    |
| FS p(∗)           | Print NV bit image                                                                                     | Bit Image        | ❌    |
| FS q(∗)           | Define NV bit image                                                                                    | Bit Image        | ❌    |
| GS !              | Select character size                                                                                  | Character        |      |
| GS $              | Set absolute vertical print position in Page mode                                                      | Print Position   | ✅    |
| GS ( A            | Execute test print                                                                                     | Miscellaneous    |      |
| GS ( C            | Edit NV user memory                                                                                    | Customize        |      |
| GS ( C            | Delete the specified record                                                                            | Customize        |      |
| GS ( C            | Store the data in the specified record                                                                 | Customize        |      |
| GS ( C            | Transmit the data in the specified record                                                              | Customize        |      |
| GS ( C            | Transmit capacity of the NV user memory currently being used                                           | Customize        |      |
| GS ( C            | Transmit the remaining capacity of the NV user memory                                                  | Customize        |      |
| GS ( C            | Transmit the key code list                                                                             | Customize        |      |
| GS ( C            | Delete all data in the NV user memory                                                                  | Customize        |      |
| GS ( D            | Enable/disable real-time command                                                                       | Miscellaneous    |      |
| GS ( E            | Set user setup commands                                                                                | Customize        |      |
| GS ( E            | Change into the user setting mode                                                                      | Customize        |      |
| GS ( E            | End the user setting mode session                                                                      | Customize        |      |
| GS ( E            | Change the memory switch                                                                               | Customize        |      |
| GS ( E            | Transmit the settings of the memory switch                                                             | Customize        |      |
| GS ( E            | Set the customized setting values                                                                      | Customize        |      |
| GS ( E            | Transmit the customized setting values                                                                 | Customize        |      |
| GS ( E            | Copy the user-defined page                                                                             | Customize        |      |
| GS ( E            | Define the data (column format) for the character code page                                            | Customize        |      |
| GS ( E            | Define the data (raster format) for the character code page                                            | Customize        |      |
| GS ( E            | Delete the data for the character code page                                                            | Customize        |      |
| GS ( E            | Set the configuration item for the serial interface                                                    | Customize        |      |
| GS ( E            | Transmit the configuration item for the serial interface                                               | Customize        |      |
| GS ( E            | Set the configuration item for the Bluetooth interface                                                 | Customize        |      |
| GS ( E            | Transmit the configuration item for the Bluetooth interface                                            | Customize        |      |
| GS ( E            | Set conditions for USB interface communication                                                         | Customize        |      |
| GS ( E            | Transmit conditions for USB interface communication                                                    | Customize        |      |
| GS ( E            | Delete the paper layout                                                                                | Customize        |      |
| GS ( E            | Set the paper layout                                                                                   | Customize        |      |
| GS ( E            | Transmit the paper layout information                                                                  | Customize        |      |
| GS ( E            | Set the control for label paper and paper with black marks                                             | Customize        |      |
| GS ( E            | Transmit the control settings for label paper and paper with black marks                               | Customize        |      |
| GS ( E            | Set internal buzzer patterns                                                                           | Customize        |      |
| GS ( E            | Transmit internal buzzer patterns                                                                      | Customize        |      |
| GS ( H            | Request transmission of response or status                                                             | Customize        |      |
| GS ( H            | Specifies the process ID response                                                                      | Customize        |      |
| GS ( H            | Specifies the offline response                                                                         | Miscellaneous    |      |
| GS ( K            | Select print control method(s)                                                                         | Miscellaneous    |      |
| GS ( K            | Select the print control mode                                                                          | 2D Code          |      |
| GS ( K            | Select the print density                                                                               | 2D Code          |      |
| GS ( K            | Select the print speed                                                                                 | 2D Code          |      |
| GS ( K            | Select the number of parts for the thermal head energizing                                             | 2D Code          |      |
| GS ( L / GS 8 L   | Set graphics data                                                                                      | 2D Code          | ✅    |
| GS ( L            | Transmit the NV graphics memory capacity                                                               | Bit Image        | 🗒️  |
| GS ( L            | Set the reference dot density for graphics                                                             | Bit Image        | ✅    |
| GS ( L            | Print the graphics data in the print buffer                                                            | Bit Image        | ✅    |
| GS ( L            | Transmit the remaining capacity of the NV graphics memory                                              | Bit Image        | 🗒️  |
| GS ( L            | Transmit the remaining capacity of the download graphics memory                                        | Bit Image        | 🗒️  |
| GS ( L            | Transmit the key code list for defined NV graphics                                                     | Bit Image        | 🗒️  |
| GS ( L            | Delete all NV graphics data                                                                            | Bit Image        | ✅    |
| GS ( L            | Delete the specified NV graphics data                                                                  | Bit Image        | ✅    |
| GS ( L / GS 8 L   | Define the NV graphics data (raster format)                                                            | Bit Image        | ✅    |
| GS ( L / GS 8 L   | Define the NV graphics data (column format)                                                            | Bit Image        | ✅    |
| GS ( L            | Print the specified NV graphics data                                                                   | Bit Image        | ✅    |
| GS ( L            | Transmit the key code list for defined download graphics                                               | Bit Image        | 🗒️  |
| GS ( L            | Delete all download graphics data                                                                      | Bit Image        | ✅    |
| GS ( L            | Delete the specified download graphics data                                                            | Bit Image        | ✅    |
| GS ( L / GS 8 L   | Define the download graphics data (raster format)                                                      | Bit Image        | ✅    |
| GS ( L / GS 8 L   | Define the download graphics data (column format)                                                      | Bit Image        | ✅    |
| GS ( L            | Print the specified download graphics data                                                             | Bit Image        | ✅    |
| GS ( L / GS 8 L   | Store the graphics data in the print buffer (raster format)                                            | Miscellaneous    | ✅    |
| GS ( L / GS 8 L   | Store the graphics data in the print buffer (column format)                                            | Bit Image        | ✅    |
| GS ( M            | Customize printer control value(s)                                                                     | Bit Image        |      |
| GS ( M            | Save the setting values from the work area into the storage area                                       | Bit Image        |      |
| GS ( M            | Load the setting values stored in the storage area to the work area                                    | Customize        |      |
| GS ( M            | Select the setting values loaded to the work area after the initialization process                     | Customize        |      |
| GS ( N            | Select character effects                                                                               | Customize        |      |
| GS ( N            | Select character color                                                                                 | Customize        |      |
| GS ( N            | Select background color                                                                                | Character        |      |
| GS ( N            | Turn shading mode on/off                                                                               | Character        |      |
| GS ( P            | Page mode control                                                                                      | Character        |      |
| GS ( P            | Set the printable area in Page mode                                                                    | Character        |      |
| GS ( Q            | Commands for drawing graphics                                                                          | Miscellaneous    |      |
| GS ( Q            | Draw line                                                                                              | Miscellaneous    |      |
| GS ( Q            | Draw rectangle                                                                                         | Miscellaneous    |      |
| GS ( k            | Set up and print the symbol                                                                            | Miscellaneous    |      |
| GS ( k            | PDF417: Set the number of columns in the data region                                                   | Miscellaneous    | ✅    |
| GS ( k            | PDF417: Set the number of rows                                                                         | 2D Code          | ✅    |
| GS ( k            | PDF417: Set the width of the module                                                                    | 2D Code          | ✅    |
| GS ( k            | PDF417: Set the row height                                                                             | 2D Code          | ✅    |
| GS ( k            | PDF417: Set the error correction level                                                                 | 2D Code          | ✅    |
| GS ( k            | PDF417: Select the options                                                                             | 2D Code          | ✅    |
| GS ( k            | PDF417: Store the data in the symbol storage area                                                      | 2D Code          | ✅    |
| GS ( k            | PDF417: Print the symbol data in the symbol storage area                                               | 2D Code          | 🗒️  |
| GS ( k            | PDF417: Transmit the size information of the symbol data in the symbol storage area                    | 2D Code          | 🗒️  |
| GS ( k            | QR Code: Select the model                                                                              | 2D Code          | ✅    |
| GS ( k            | QR Code: Set the size of module                                                                        | 2D Code          | ✅    |
| GS ( k            | QR Code: Select the error correction level                                                             | 2D Code          | ✅    |
| GS ( k            | QR Code: Store the data in the symbol storage area                                                     | 2D Code          | ✅    |
| GS ( k            | QR Code: Print the symbol data in the symbol storage area                                              | 2D Code          | ✅    |
| GS ( k            | QR Code: Transmit the size information of the symbol data in the symbol storage area                   | 2D Code          | 🗒️  |
| GS ( k            | MaxiCode: Select the mode                                                                              | 2D Code          | ✅    |
| GS ( k            | MaxiCode: Store the data in the symbol storage area                                                    | 2D Code          | 🗒️  |
| GS ( k            | MaxiCode: Print the symbol data in the symbol storage area                                             | 2D Code          | 🗒️  |
| GS ( k            | MaxiCode: Transmit the size information of the symbol data in the symbol storage area                  | 2D Code          | ✅    |
| GS ( k            | 2-dimensional GS1 DataBar: Set the width of the module                                                 | 2D Code          | ✅    |
| GS ( k            | 2-dimensional GS1 DataBar: GS1 DataBar Expanded Stacked maximum width setting                          | 2D Code          | ✅    |
| GS ( k            | 2-dimensional GS1 DataBar: Store data in the symbol storage area                                       | 2D Code          | 🗒️  |
| GS ( k            | 2-dimensional GS1 DataBar: Print the symbol data in the symbol storage area                            | 2D Code          | 🗒️  |
| GS ( k            | 2-dimensional GS1 DataBar: Transmit the size information of the symbol data in the symbol storage area | 2D Code          | 🗒️  |
| GS ( k            | Composite Symbology: Set the width of the module                                                       | 2D Code          | ✅    |
| GS ( k            | Composite Symbology: GS1 DataBar Expanded Stacked maximum width setting                                | 2D Code          | ✅    |
| GS ( k            | Composite Symbology: Select HRI character font                                                         | 2D Code          | ✅    |
| GS ( k            | Composite Symbology: Store the data in the symbol storage area                                         | 2D Code          | 🗒️  |
| GS ( k            | Composite Symbology: Print the symbol data in the symbol storage area                                  | Miscellaneous    | 🗒️  |
| GS ( k            | Composite Symbology: Transmit the size information of the symbol data in the symbol storage area       | 2D Code          | 🗒️  |
| GS ( k            | Aztec Code: Set the number of mode types and data layers                                               | Miscellaneous    | ✅    |
| GS ( k            | Aztec Code: Set the size of the module                                                                 | Miscellaneous    | ✅    |
| GS ( k            | Aztec Code: Set the error correction level                                                             | 2D Code          | ✅    |
| GS ( k            | Aztec Code: Store the data in the symbol storage area                                                  | 2D Code          | 🗒️  |
| GS ( k            | Aztec Code: Print the symbol data in the symbol storage area                                           | 2D Code          | 🗒️  |
| GS ( k            | Aztec Code: Transmit the size information of the symbol data in the symbol storage area                | 2D Code          | 🗒️  |
| GS ( k            | DataMatrix: Set the symbol type number of columns number of rows                                       | 2D Code          | ✅    |
| GS ( k            | DataMatrix: Set the size of the module                                                                 | 2D Code          | ✅    |
| GS ( k            | DataMatrix: Store the data in the symbol storage area                                                  | 2D Code          | 🗒️  |
| GS ( k            | DataMatrix: Print the symbol data in the symbol storage area                                           | 2D Code          | 🗒️  |
| GS ( k            | DataMatrix: Transmit the size information of the symbol data in the symbol storage area                | 2D Code          | 🗒️  |
| GS *(∗)           | Define downloaded bit image                                                                            | Bit Image        | ❌    |
| GS /(∗)           | Print downloaded bit image                                                                             | Bit Image        | ❌    |
| GS :              | Start/end macro definition                                                                             | Macro Function   |      |
| GS B              | Turn white/black reverse print mode on/off                                                             | Character        |      |
| GS C 0(∗)         | Select counter print mode                                                                              | Counter Printing | ❌    |
| GS C 1(∗)         | Select count mode (A)                                                                                  | Counter Printing | ❌    |
| GS C 2(∗)         | Set counter                                                                                            | Counter Printing | ❌    |
| GS C ;(∗)         | Select count mode (B)                                                                                  | Counter Printing | ❌    |
| GS D              | Specify Windows BMP graphics data                                                                      | Bit Image        |      |
| GS D              | Define Windows BMP NV graphics data                                                                    | Bit Image        |      |
| GS D              | Define Windows BMP download graphics data                                                              | Bit Image        |      |
| GS H              | Select print position of HRI characters                                                                | Barcode          |      |
| GS I              | Transmit printer ID                                                                                    | Miscellaneous    |      |
| GS L              | Set left margin                                                                                        | Print Position   |      |
| GS P              | Set horizontal and vertical motion units                                                               | Miscellaneous    | ✅    |
| GS Q 0(∗)         | Print variable vertical size bit image                                                                 | Bit Image        | ❌    |
| GS T              | Set print position to the beginning of print line                                                      | Print Position   |      |
| GS V              | Select cut mode and cut paper                                                                          | Mech. Control    |      |
| GS W              | Set print area width                                                                                   | Print Position   |      |
| GS \              | Set relative vertical print position in Page mode                                                      | Print Position   |      |
| GS ^              | Execute macro                                                                                          | Macro Function   |      |
| GS a              | Enable/disable Automatic Status Back (ASB)                                                             | Status           |      |
| GS b              | Turn smoothing mode on/off                                                                             | Character        |      |
| GS c(∗)           | Print counter                                                                                          | Counter Printing | ❌    |
| GS f              | Select font for HRI characters                                                                         | Barcode          | ✅    |
| GS g 0            | Initialize maintenance counter                                                                         | Miscellaneous    |      |
| GS g 2            | Transmit maintenance counter                                                                           | Miscellaneous    |      |
| GS h              | Set barcode height                                                                                     | Barcode          | ✅    |
| GS j              | Enable/disable Automatic Status Back (ASB) for ink                                                     | Status           |      |
| GS k              | Print barcode                                                                                          | Barcode          | ✅    |
| GS r              | Transmit status                                                                                        | Status           |      |
| GS v 0(∗)         | Print raster bit image                                                                                 | Bit Image        | ❌    |
| GS w              | Set barcode width                                                                                      | Barcode          | ✅    |
| GS z 0            | Set online recovery wait time                                                                          | Miscellaneous    |      |
