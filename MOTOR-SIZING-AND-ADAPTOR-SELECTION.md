# DC Motor Selection

## # Torque = F*r 
## # Where , F = force r = radius
##         
## # F = umg 
## # Where , u = coefficient of friction 
## # m = mass 
## # g = acceleration due to gravity 
## # volume of acrylic sheet = 12cm^3 
## # Density of acrylic sheet =1.185g/cm^3 
## # Mass of acrylic sheet = Density of acrylic sheet * volume of acrylic sheet                                                                                    
##                       = 1.185 * 12
##                       = 14.22g
##                       = 0.0142kg
## # Total Mass = Mass of acrylic sheet + Mass of 200 rpm motor + Mass of other parts
## # Total mass = 0.091 kg
## # F = mg
##   = 0.091*9.8
##   = 0.900N
## # Torque = F*r
##        = 0.900*17
##        = 13.5 kg-cm
## # To lift 13.5 kg-cm torque we need two DC motors of 3.5 rpm which holds 7kg-cm torque.

## # To run the slider we need 200 rpm motor which requires less torque and gives more speed. 
##  
##  # Adapter Selection

## #  DC motor 1 = 3.5 rpm
## #  DC motor 2 = 3.5 rpm
## #  DC motor 3 = 200 rpm

## # Current through 3.5 rpm DC motors is 70 mA.
## # Current through 200 rpm DC motors is 300 mA.

## # For all three motors by combining current we get almost 400 mA of current. So we need 12V Adapter.

##        
