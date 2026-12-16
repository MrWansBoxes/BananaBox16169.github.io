## Design

This is A Team's robot for our BIOBUZZ qualifiers. The biggest decision we made
early on was putting the shooter on a **turret**. Instead of turning the whole
robot to line up every shot, the driver can focus on driving and picking up
POLLEN while the turret keeps the shooter pointed at the HIVE.

The rest of the robot is pretty simple. It has a mecanum drivetrain, a roller
intake across the front, and a transfer that holds the POLLEN until we're ready
to shoot. Up top, a flywheel launches the balls off a hood that we can angle for
different distances. A camera on the turret watches the AprilTags on the HIVE,
so the robot knows which CELL is up. We modeled the whole robot in **Onshape**
first, and the picture here is a render of that model.

## Programming

We write our code in **Java** in Android Studio, starting from the Pedro Pathing
Quickstart. The code is split into subsystems: drivetrain, intake, turret, and
shooter. Each one takes care of its own motors and servos and gives us a few
simple commands, like intake, aim, and shoot.

Setting it up this way made autonomous and TeleOp a lot easier to write, because
they both use the same commands. When we fix something in the turret code, it's
fixed everywhere. We chain commands together with Pedro's Ivy library, so taking
a shot is basically "wait until the turret is lined up and the flywheel is up to
speed, then feed." **Pedro Pathing** runs our autonomous paths, and it also tells
the turret where the robot is, so it can aim from anywhere on the field.

We also made test OpModes for each subsystem, so we can tune one piece at a time.

Our code is public on [GitHub](https://github.com/MrWansBoxes/16169-BioBuzz-Qual)
if you want to take a look.
