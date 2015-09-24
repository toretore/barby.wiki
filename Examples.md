This page is dedicated of document used examples of Barby.
If you have one, please add it here, and help the community.

### <a href="#code39_ext" name="code39_ext">Code 39 Extended (or not)</a>
In order to support both Code 39 and Code 39 Extended you can just use as follow

    require 'barby/barcode/code_39'
    require 'barby/outputter/png_outputter'
    barcode39 = Barby::Code39.new(barcode_data) # Default value is false
    barcode39_ext = Barby::Code39.new(barcode_data, true)

    # And if you want it PNG style
    File.open('barcode39.png', 'w'){|f| f.write barcode39.to_png }
    File.open('barcode39_ext.png', 'w'){|f| f.write barcode39_ext.to_png }
