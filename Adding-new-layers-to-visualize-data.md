The colors that are used to visualize data on the map can be easily customized. New layers and colordrops to them can be added from ruby console or from seeds.rb file. Example from seeds.rb:

layer2=Layer.create sensor_type_id:st1.id, name:st1.name+" temp1"  
  
layer2.color_drops.create value:-30, color:"204,255,255"  
layer2.color_drops.create value:-20, color:"0,255,255"  
layer2.color_drops.create value:-10, color:"102,178,255"  
layer2.color_drops.create value:0, color:"0,102,204"  
layer2.color_drops.create value:10, color:"204,153,255"  
layer2.color_drops.create value:20, color:"255,102,255"  
layer2.color_drops.create value:30, color:"204,0,102"  

(here st1 is defined earlier with st1=SensorType.create name:"Temperature")

 
Values should be given from smallest value to the biggest. The code uses RGBA colors but the alpha value is given elsewhere in the code thus the color should be given to database in RGB form with three numbers. For example color red would be "255,0,0”. The number of colordropps on a layer is arbitrary. The colors for the values between the given values are created automatically. 

Actually used layers are currently hard-coded in the code. To use a new layer in the application changes are needed at least in gdal_job.rb and mapLegend.js.erb to make the layer_name or layer_id in database queries to correspond the desired layer.