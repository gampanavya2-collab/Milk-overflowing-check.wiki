Welcome to the Milk-overflowing-check wiki!
a = str(input("check the milk status"))
b = str(input("checking the milk status"))

temperature = float(input("enter temperature of the milk in c:  "))
level = float(input("enter the level of milk in (cm): "))

calibrated_temperature = temperature - 2

not_boiling_temperature = 90
boiling_temperature = 94
overflowingdistance = 4


while True:
    
  if calibrated_temperature == not_boiling_temperature:
    print("milk not boiling")
  elif not_boiling_temperature <= calibrated_temperature < boiling_temperature:
    print("milk is heating")

  elif calibrated_temperature >= boiling_temperature and level > overflowingdistance:
    print("milk is boiling and not overflowing")

  elif calibrated_temperature  >= boiling_temperature and level <= overflowingdistance:
    print("alert,milk is overflowing,turn off the gas")
  else:
      print("milk status is not sure,make sure to check the tove")
  break