# Document the detailed sequence of operation needed for all of the robot controls during TeleOp
Anything here written by Dan should be considered reference only. It all needs to be redone to match what we actually want

Document and code full set of subsystems (These may already be coded but we should get them documented)
- Intake
   - Public variables
   - Public methods
      - void Intake_Enable()
      - void Intake_Disable()
      - bool Intake_Has_Note()
   - Private variables
   - Private methods
      - void Intake_Only()
      - void Intake_Shooter()
Shooter
   - Public variables
   - Public methods
      Shoot () //shoot the note
   - Private variables
   - Private methods
LED // will need an intake and a shooter instance of this
   - Public variables
   - Public methods
      Set_LED (color, flash) //explicitly set the color of the LED and if they are flashing or not
      Save_LED () //save the current state of the LED color and Flashing
      Restore_LED () //restore the previous LED state
   - Private variables
      bool Flash
      COLOR ledColor
   - Private methods
Arm
   - Public variables
   - Public methods
      - ArmPosition () // returns the arm position as an angle
      - ArmState () // returns if arm is in the Intake, Amp, or Middle position
   - Private variables
   - Private methods

## Automatic alignment and intake:
While <left trigger> is held
   Save_LED   
   Set_LED(Yellow, True)
   <Disable driver controls>
   <Align Robot to note>
   <Enable Intake>
   <drive over note> //in the intake method, the LED will be set to solid green once the note is successfully "intaked" or "intaken", maybe "intook"
If <left trigger> is released 
   if Intake_Has_Note()
      Set_LED(Green, False)
   else
      reverse intake motor for <2> seconds // this should clear a note that is partially intooken but has not reached "fully in" yet
      Restore_LED() 
   <enable driver controls>

## Manual intake:
while <left bumper> is held
   Intake_Enable()
if <left bumper> is released
   Intake_Disable