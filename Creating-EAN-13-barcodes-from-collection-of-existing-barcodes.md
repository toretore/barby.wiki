### This example is chosen as there is an assumption made by the gem on source data.  
Assuming:  `Item has_many :barcodes`
```
require 'barby/barcode/ean_13'

items.each do |item|  
  item_barcode = item.barcodes.first.barcode  
  barcode = Barby::EAN13.new(item_barcode[0...-1])  
  barcode.to_html.html_safe  
end
```
The library `ean_13.rb`  specifies 
```
#EAN-13 barcodes have 12 digits + check digit  
    FORMAT = /^\d{12}$/
```
Thus the data submitted should exclude the check digit.  This library then calculates and produces the check digit.  
Submitting 13 characters will result in a `data not valid` error.

As opposed to :

require 'barby/barcode/data_matrix'

`matrix_barcode = Barby::DataMatrix.new(item_barcode)`
which accepts a 13 character input