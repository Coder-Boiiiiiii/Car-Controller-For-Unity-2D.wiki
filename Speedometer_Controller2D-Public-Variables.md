## General Settings

**Car** - Attach the RigidBody 2D of the car to this.

**Maximum_Speed** - The maximum speed of the car.

**Minimum_Speed_Arrow_Angle** - The rotation of the needle when it is at the lowest speed (0).

**Maximum_Speed_Arrow_Angle** - The rotation of the needle when it is at the top/maximum speed.

## Gears Setting

**Gear_Speeds** - The list with the speed of each gear.

## UI Settings

**Speed_Text** - The Text object for the speed.

**Arrow** - The rect-transform for the arrow.

**Gear_Text** - The text object that represents the gear.

## Audio Settings

**Use_Audio_Settings** - Boolean to enable/disable audio.

**Gear_Shift_Up** - Audio source for the gear shift-up sound.

**Gear_Shift_Down** - Audio Source for the gear shift down sound.

## Script Reference(s)

**car_controller_script** - Reference to the "Car_Controller_2D" script.

## Debug

_These are read-only values_

**Current_Gear** - The current gear (the one displayed on the "Gear_Text".

**Current_Gear_num** - The current gear number.

**is_reversing** - boolean for if the car is reversing.

**is_braking** - boolean for if the car is braking.

**speed_is_zero** - boolean for if the car's speed is 0.