# What is PID?
PID stands for Proportional, Integral, and Derivative. At a very basic level, it is designed to make a dependent variable as close to a target (or “set point”) as possible by altering an independent variable. In this case, the independent variable is the rotation input to the chassis, the dependent variable the gyro reading, and the set point the desired robot heading. The way that PID achieves this behavior is through its three parts:

### Proportional: 
This is the easiest to understand part of PID. It is the error, the difference between the dependent variable and the set point. The larger the error is in a specific direction, proportional moves in an opposite direction of the error (it is proportional to the error).
### Integral: 
The problem with proportional is that at a certain point, the proportional value will simply be too small to actually provide enough power to the motors to overcome the inertia of the robot’s motors at all, resulting in power being sent to the motors, but nothing actually happening and the PID stuck in a loop 1 or 2 degrees from the target value. To fix this, the Integral value is the sum of all previous error values. This solves the problem of the motors not having enough power, as the integral will sum until there is enough power to move the motors, but it also solves any inherent bias the robot might have (such as one motor having more friction than the others, causing the robot to tend towards a certain rotational direction), as as long as the robot is on average turning the same amount left as right, the integral will be close to 0 unless it is biased towards a certain side, in which case the integral will correct this.
### Derivative: 
The derivative is the final variable in a PID system. It is designed to oppose the proportional, so that the robot does not overcorrect to one side and then back again (doing so can result in an oscillating movement, as seen in the graph of proportional values over time to the right). The way derivative does this is by finding the slope of the proportional, by evaluating the (currentError - previousError) / deltaTime (where deltaTime is the difference in time between when the current error was found and when the previous error was found). This allows for the robot to not overcorrect to one side, allowing the proportional to be fast and responsive without overcorrecting.

The output of a PID function is each of these functions, multiplied by a certain value for each of them, which allows each part of PID to be assigned a weight. These weights help to 'tune' the PID controller to perfectly adjust the system without any overshoot, undershoot, or oscillation, as the PID system must be tuned to reflect differences in inertia, responsiveness, etc. between different systems that the same PID code might control.

# Coding a PID Controller:
The easiest way to code a PID Controller is to start with the P component, add the I component, and finally the D component. When you break it down like this, each element is actually fairly simple. When coding this, we're going to allow the error (the difference between the dependent and independent variable) to be an input to the class, calculated outside of the PID class, rather than something calculated inside the class, as this makes it clearer what the target is where the PID code is being used (`PID.update(targetAngle - currentAngle);` being clearer than `PID.setpoint(targetAngle)` somewhere else in the code and `PID.update(currentAngle)` in the main call to the PID class). This also makes this one PID class more flexible for different coding situations.

## PID Pseudocode
To summarize what this program is doing and as an introduction to coding it, here's an list of what all the code does (basically pseudocode):
1. Initialize weights
2. Initialize integral
3. Initializes previous error and time for finding the derivative
4. Has a constructor method to create a PID object and setting the weights
5. Has an update method that:
* Adds the error to the integral/sum
* Calculates the rate of change by finding the difference in time and error, then the difference in error divided by the difference in time
* Sets the previous variables to the current values for the next loop
* Sets a P, I, and D component that is the weighted version of the error, integral/sum, and rate of change/derivative
* Returns the sum of all the components

## Coding the P component:
The P component is the simplest element of the PID controller. All it is doing is generating a correction in the opposite direction of the error, in a magnitude _proportional_ to the error. We start with a class that contains:
* a `double` variable that is our `proportionalWeight` (how much influence the proportional component will have on the final correction) 
* a constructor that sets that variable

Once that's coded, it should look something like this:
```Java
package org.firstinspires.ftc.utilities;

public class P {

    //initializes Proportional weight variable
    private double proportionalWeight;

    //constructor for method, inputs proportionalWeight and creates a P object
    public P(double proportional) {
        this.proportionalWeight = proportional;
    }

}
```
Now that we have a class that we can construct and that contains a weight, we need to make the method that we'll call in our Tele-Op that we give the error and get the correction the class has calculated. To do this, we need to create a method called `update` that will return a correction as a `double` and take an error input. Then, in the method, the program needs to:
1. calculate a `pComponent` that will be our `error * proportionalWeight`, since the pComponent is the weighted error
2. return the `pComponent`

Our final `update` method will look something like this:

```Java
    //updates error and returns the correction
    public double update(double error){

        //sets the pComponent by multiplying the error by the proportionalWeight
        double pComponent = error * proportionalWeight;

        //returns the correction
        return pComponent;

    }
```

And our final Proportional Controller class will look like this:
```Java
package org.firstinspires.ftc.utilities;

public class P {

    //initializes Proportional weight variable
    private double proportionalWeight;

    //constructor for method, inputs proportionalWeight and creates a P object
    public P(double proportional) {
        this.proportionalWeight = proportional;
    }

    //updates error and returns the correction
    public double update(double error){

        //sets the pComponent by multiplying the error by the proportionalWeight
        double pComponent = error * proportionalWeight;

        //returns the correction
        return pComponent;

    }

}
```
## Coding the I component:
Now that we have a simple Proportional class, we can move on to adding an Integral section to our code. The integral will sum up all the errors (and a fun fact, the integral is the same integral from calculus, as this function is taking the integral of the space under the graph of the proportional). The reason for having the integral is two-fold: 
1. If the proportional being weighted more causes the system to overshoot, and the proportional being weighted less causes it to undershoot, the proportional can be set to undershoot to get rid of any oscillation, and then the small errors that aren't enough to effect the proportional enough to change the system will add up, and the integral will move the system to being exactly on the setpoint.
2. If the system is biased to one side (for instance a robot where one side experiences more resistance than the other, and thus while going forward will constantly turn slightly to one side), the sum of errors will provide a correction for that bias. To put it another way, if there isn't a bias, there will be a roughly equal number of errors to each side of the set point, the integral will sum to 0, but if there are more errors to one side than the other, the integral will sum to something other than 0 and correct the bias.

Now that we understand why we need an integral, we can move on to actually coding it. We're starting from the code we wrote for the Proportional and adding onto it, so the first thing we need to do is add a few variables to the opening declarations. Right now, we just have this:
```Java
    //initializes Proportional weight variable
    private double proportionalWeight;
```
We need to add an `integralWeight`, and then we have to also add a double that we'll use for the actual integral, the sum of the errors. Also, we're not going to have the integral variable in our constructor, so we need to make that start at 0 rather than just being initialized so we don't get any null errors:
```Java
    //initializes Proportional and Integral weight variable
    private double proportionalWeight;
    private double integralWeight;

    //initializes the integral sum, the sum of errors
    private double integralSum = 0;
```
And now that we've added the variables we need, we need to add them to our constructor:
```Java
    //constructor for method, inputs weights and creates a PI object
    public PI(double proportional, double integral) {
        this.proportionalWeight = proportional;
        this.integralWeight = integral;
    }
```
Alright, now we can move on to the fun part. Right now, we just have this in our update class:
```Java
    //updates error and returns the correction
    public double update(double error){

        //sets the pComponent by multiplying the error by the proportionalWeight
        double pComponent = error * proportionalWeight;

        //returns the correction
        return pComponent;

    }
```
We need to add a few things to this class:
1. A statement at the beginning of update, adding the new error to the `integralSum`
2. A statement calculating an `iComponent` that will be our `integralSum * integralWeight`, since the iComponent is the weighted integral
3. Add the `iComponent` to the `pComponent` before the return statement, so the integral will be part of our final returned correction

Our final update class will look like this:
```Java
    //updates error and returns the correction
    public double update(double error){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight

        //returns the correction
        return pComponent + iComponent;

    }
```
And our final class with proportional and integral will look like this:
```Java
    package org.firstinspires.ftc.utilities;

public class PI {

    //initializes Proportional and Integral weight variable
    private double proportionalWeight;
    private double integralWeight;

    //initializes the integral sum, the sum of errors
    private double integralSum = 0;

    //constructor for method, inputs weights and creates a PI object
    public PI(double proportional, double integral) {
        this.proportionalWeight = proportional;
        this.integralWeight = integral;
    }

    //updates error and returns the correction
    public double update(double error){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight

        //returns the correction
        return pComponent + iComponent;

    }

}
```
## Coding the Derivative component
Alright, here's where things get interesting. The derivative is actually working _against_ the P and I components. What it's doing is making sure that the system doesn't move too fast and overshoot the target, and also to make sure that the system doesn't have any oscillation caused by repeated overshoots. The derivative is going to be the rate of change of the error, which will tell us how fast the error is changing. You might know the rate of change as the slope (basically, rise/run of the graph of the error at a specific point). For PID, the graph of the error is over time, so we'll need to find the difference in error, `currentError - previousError`, which is also known as the `deltaError` (delta meaning difference), and the `deltaTime`, using the `System.currentTimeMillis()` call. Then, we'll find the rate of change, which is the instant rise/run, so `deltaError / deltaTime`. So let's add the variables we need for the derivative:
* A `derivativeWeight` like the `integralWeight` and the `proportionalWeight`
* `previousError`, which we'll be using to find the `deltaError` (and which we won't be defining in the constructor so we'll set to 0)
* `previousTime`, which we'll be using to find the `deltaTime`, and which we want to set to the current time in milliseconds since we won't be defining it in the constructor, so we'll want to set it to `System.currentTimeMillis()`. Also, this variable will have to be a `long` and not a `double`, since there are too many milliseconds since 1970 to fit within a `double`

After we've added these new variables, our variable definitions will look like this:
```Java
    //initializes Proportional and Integral weight variable
    private double proportionalWeight;
    private double integralWeight;
    private double derivativeWeight;

    //initializes the integral sum, the sum of errors
    private double integralSum = 0;

    //initializes the previousError and PreviousTime, which allows the Rate of Change to be calculated
    private double previousError = 0;
    private long previousTime = System.currentTimeMillis();
```
We also need to add the `derivativeWeight` to our constructor:
```Java
    //constructor for method, inputs weights and creates a PID object
    public DemoPID(double proportional, double integral, double derivative) {
        this.proportionalWeight = proportional;
        this.integralWeight = integral;
        this.derivativeWeight = derivative;
    }
```
Now to add the derivative to our `update` method. First, we need to calculate the rate of change, which we'll be doing in 3 steps:
1. Calculating the `deltaTime` by checking the current system time using `System.currentTimeMillis()` and then subtracting the previousTime variable, then finally dividing that all by 1000 since we want deltaTime to be in milliseconds and not seconds, and so that we can use a `double` rather than a `long`
2. Calculating `deltaError` by subtracting our `previousError` from our current `error`
3. Calculating the rate of change by diving `deltaError` by `deltaTime`

This will look something like this:
```Java
    double deltaTime = (System.currentTimeMillis() - previousTime) / 1000; //finds the difference, or delta, in time between updates, in seconds
    double deltaError = error - previousError; //finds the difference, or delta, in time between updates
    double rateOfChange = deltaError/deltaTime;
```
Also, now that we've used our `previousError` and `previousTime` variables, we need to set them to the current error and time to get the code ready for the next cycle:
```Java
    previousError = error; //sets previousError for next loop
    previousTime = System.currentTimeMillis(); //sets previousTime for next loop
```
Then, we need to set a `dComponent` variable to be the weighted rate of change, or weighted derivative:
```Java
    double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
    double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight
    double dComponent = rateOfChange * derivativeWeight; //sets the dComponent by multiplying the rate of change by the derivativeWeight
```
And finally, we need to add to the `dComponent` to the returned correction:
```Java
    //returns the correction
    return pComponent + iComponent + dComponent;
```
Our final update method looks like this:
```Java
    //updates error and returns the correction
    public double update(double error){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double deltaTime = (System.currentTimeMillis() - previousTime) / 1000; //finds the difference, or delta, in time between updates, in seconds
        double deltaError = error - previousError; //finds the difference, or delta, in time between updates
        double rateOfChange = deltaError/deltaTime;

        previousError = error; //sets previousError for next loop
        previousTime = System.currentTimeMillis(); //sets previousTime for next loop

        double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight
        double dComponent = rateOfChange * derivativeWeight; //sets the dComponent by multiplying the rate of change by the derivativeWeight

        //returns the correction
        return pComponent + iComponent + dComponent;

    }
```
And our final PID class looks like this:
```Java
    package org.firstinspires.ftc.utilities;

public class DemoPID {

    //initializes Proportional and Integral weight variable
    private double proportionalWeight;
    private double integralWeight;
    private double derivativeWeight;

    //initializes the integral sum, the sum of errors
    private double integralSum = 0;

    //initializes the previousError and PreviousTime, which allows the Rate of Change to be calculated
    private double previousError = 0;
    private long previousTime = System.currentTimeMillis();

    //constructor for method, inputs weights and creates a PID object
    public DemoPID(double proportional, double integral, double derivative) {
        this.proportionalWeight = proportional;
        this.integralWeight = integral;
        this.derivativeWeight = derivative;
    }

    //updates error and returns the correction
    public double update(double error){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double deltaTime = (System.currentTimeMillis() - previousTime) / 1000; //finds the difference, or delta, in time between updates, in seconds
        double deltaError = error - previousError; //finds the difference, or delta, in time between updates
        double rateOfChange = deltaError/deltaTime;

        previousError = error; //sets previousError for next loop
        previousTime = System.currentTimeMillis(); //sets previousTime for next loop

        double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight
        double dComponent = rateOfChange * derivativeWeight; //sets the dComponent by multiplying the rate of change by the derivativeWeight

        //returns the correction
        return pComponent + iComponent + dComponent;

    }

}
```

# Adding PID to a Tele-Op and Tuning
Our PID class will work as is, but if we want to tune the weights, we'll need to redownload our code each time. To solve this, we'll use something called FTCDashboard. FTC Dashboard allows us to change the value of variables while a program is running from our computer, by hosting a website directly from the robot controller (it's pretty cool). To do this, we'll make another class within our "Utilities" folder, called PIDWeights, then add the annotation `@Config`, which will tell FTCDashboard that these are variables we want to be able to change. After this, we'll make `public static double` variables for our `proportionalWeight`, `integralWeight`, and `derivativeWeight`, and instantiate those variables at `0`:
```Java
package org.firstinspires.ftc.teamcode.Utilities;

import com.acmerobotics.dashboard.config.Config;

@Config
public class PIDWeights {
    public static double proportionalWeight = 0;
    public static double integralWeight = 0;
    public static double derivativeWeight = 0;
}
```
Now that we have a class that contains some weights we can use for debugging, we'll go back into our PID class. Here, we'll be creating a new tuning version of the `update` method, by overloading the `update` method. This update method won't just take a `double error` input, but also a `boolean isTuning` variable. Copy the update method, then add this new parameter:
```Java
    //updates error and returns the correction, using weights from Dashboard for tuning.
    public double update(double error, boolean isTuning){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double deltaTime = (System.currentTimeMillis() - previousTime) / 1000; //finds the difference, or delta, in time between updates, in seconds
        double deltaError = error - previousError; //finds the difference, or delta, in time between updates
        double rateOfChange = deltaError/deltaTime;

        previousError = error; //sets previousError for next loop
        previousTime = System.currentTimeMillis(); //sets previousTime for next loop

        double pComponent = error * proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * integralWeight; //sets the iComponent by multipling the integral by the integralWeight
        double dComponent = rateOfChange * derivativeWeight; //sets the dComponent by multiplying the rate of change by the derivativeWeight

        //returns the correction
        return pComponent + iComponent + dComponent;

    }
```
Now, let's use the variables from our PIDWeights class instead of the weights unique to this PID object in our class:
```Java
//updates error and returns the correction, using weights from Dashboard for tuning.
    public double update(double error, boolean isTuning){

        integralSum += error; //adds the current error to the sum of errors, or the integral

        double deltaTime = (System.currentTimeMillis() - previousTime) / 1000; //finds the difference, or delta, in time between updates, in seconds
        double deltaError = error - previousError; //finds the difference, or delta, in time between updates
        double rateOfChange = deltaError/deltaTime;

        previousError = error; //sets previousError for next loop
        previousTime = System.currentTimeMillis(); //sets previousTime for next loop

        double pComponent = error * PIDWeights.proportionalWeight; //sets the pComponent by multiplying the error by the proportionalWeight
        double iComponent = integralSum * PIDWeights.integralWeight; //sets the iComponent by multipling the integral by the integralWeight
        double dComponent = rateOfChange * PIDWeights.derivativeWeight; //sets the dComponent by multiplying the rate of change by the derivativeWeight

        //returns the correction
        return pComponent + iComponent + dComponent;

    }
```
Now, if we add a boolean `true` (or `false` but for clarity we'll always set it to true), Java will recognize that there is an additional input and it should use our tuning method. This is useful, because now we can put it in our Tele-Op and tune variables before we hard-code them into our PID constructor. (And we will want to hardcode them, since right now every instance of PID that uses the tuning version of `update` will reference the same weights rather than the weights we give it in the constructor, and we may want to use multiple different instances of PID for multiple things, like one rotational controller, one PID that controls the RPM of our motors, one for an attachment, etc.

We still need to do a few more things to actually get PID working and in our Tele-Op. First, we'll go into our Tele-Op and declare a PID variable where we've declared the rest of our variables. We'll also need to declare a setPoint variable at 0, since we'll be using this PID to control our rotation:
```Java
@TeleOp(name="LAB 1: TeleOp", group="Iterative Opmode")
public class IterativeTeleOp extends OpMode {

    // Declare OpMode members.
    private ElapsedTime runtime = new ElapsedTime();
    private DcMotor demoMotor;
    private PID pid;
    private double setPoint = 0;
```
Then, in `init`, we'll actually instantiate our `pid` object by calling the constructor of our PID function, for now just using 0, 0, and 0 for our weights (we'll add some later).
```Java
    public void init() {
        setOpMode(this);
        pid = new PID(0, 0, 0);
```
Finally, in our `loop`, we'll actually call the update method, for now using our tuning version. Our error will be our `IMU.getAngle()` (the current angle of the robot) minus our `setPoint`, the angle we want the robot to be at. We'll also set a double `correction` variable to the output of our `update` call to later use for setting our rotation:
```Java
    private double correction = pid.update(IMU.getAngle() - setPoint, true);
```
Now, we need to do some logic to figure out whether or not we should be using this correction. If we're turning manually and we simply add this correction to the gamepad input, the PID will try and fight the gamepad to keep the robot pointed the same direction. So, we'll create a `private double rotation` variable that will be our input to the `setDrivePower` method. Then, we'll check if the thumbstick is being pressed, and if it is, we'll use the thumbstick input, and if not, we'll use the PID input:
```Java
    private double rotation;
    if(!(controller.leftStick().x == 0)){
        rotation = controller.leftStick().x;
    }else{
        rotation = correction;
    }
```
However, there's still a bit of a problem. Once we finish turning manually, the PID will try and just turn back to the same point we were at before. To solve this, we'll add a `private boolean wasTurning`variable up before init with the rest of our variable declarations:
```Java
@TeleOp(name="LAB 1: TeleOp", group="Iterative Opmode")
public class IterativeTeleOp extends OpMode {

    // Declare OpMode members.
    private ElapsedTime runtime = new ElapsedTime();
    private DcMotor demoMotor;
    private PID pid;
    private double setPoint = 0;
    private boolean wasTurning;
```
Then, we'll add to our `else` statement another `if` statement that checks if the robot was turning on the last cycle (and, because we're in `else` thus isn't now, and has just stopped turning), and in that if we'll set the `setPoint` to our current angle and resets the `wasTurning` variable to `false;`. We'll also make the `if` statement set `wasTurning` to true:
```Java
    private double rotation;
    if(!(controller.leftStick().x == 0)){
        rotation = controller.leftStick().x;
        wasTurning = true;
    }else{
        if(wasTurning){
            setPoint = IMU.getAngle();
            wasTurning = false;
        }
        rotation = correction;
    }
```
We also want a way to make our robot turn 90 degrees to the side, for tuning, and for driving purposes. Later, we'll make the robot able to turn to exactly 90 degrees (or 180, or whatever) relative to it's starting position, but we'll need some more code for that. For now, we'll make a method that adds 90 to the setpoint whenever a button is pressed. We'll put this above our update call.
```Java
    if(controller.circle.isPressed()){
        setPoint += 90;
    }
```
Now our robot will correct it's direction when it's not turning! Now we'll tune the robot's constants using FTCDashboard.
## Tuning
Once you download your code, you can go to `192.168.43.1:8080/dash` to access FTCDashboard. On the side, where it says Configuration, you should see a box, where you can enter your weights for PID. You can make your PID turn 90 degrees by starting your Tele-Op and pressing the circle button, but you'll see that right now it doesn't do that. Slowly increase your proportionalWeight starting at .01 until it turns. Congrats, you have a working turning function! Now, tune the rest of your weights, using this guide from Gm0:

The most important thing to know while tuning a PID loop is how each of the terms affects the output. This can allow you to see which gains need to be adjusted.

For example, if the target is not reached but instead the setpoint begins to oscillate around the target, it means there is not enough D gain. If the target is eventually reached, albeit very slowly, that means there is not enough P gain or the D gain is too high.

In brief, the P variable drives the error towards zero, the I variable corrects for steady state error, and the D variable dampens the effects of the P variable, more so as error approaches zero, which prevents overshoot.

The most common method for tuning a PID controller is as follows:

1. Set the I and D gains to zero

1. Increase the P gain until there are oscillations around the target

1. Increase the D gain until no overshoot occurs

1. If there is steady state error, increase the I gain until it is corrected

An important thing to note is that most systems do not need both I and D control. Generally, systems without a lot of friction do not need an I term, but will need more D control. Systems with a lot of friction, on the other hand, generally do not need D control because the friction facilitates deceleration but need I control because the friction prevents the system from reaching the target otherwise.

### Hardcoding your Weights
Congrats, you have a fully tuned PID system! Finally, we want to hardcode each of these weights, since as we said earlier, we want to make sure we can use the PID class for different things as well. Write down the current PID weights you're using, and enter them into your constructor in `init`. Now, we can go to where we call update, and just remove the `, true` from our call to that method. We've made a fully functioning rotation controller!

## Additional info:
* [Game Manual 0 Page on PID]( gm0.org/en/latest/docs/software/control-loops.html)

* [PID - Wikipedia](en.wikipedia.org/wiki/PID_controller#:~:text=A%20proportional%E2%80%93integral%E2%80%93derivative%20controller,continuously%20calculates%20an%20error%20value)

* [Ni White Paper on PID Theory](www.ni.com/en-us/innovations/white-papers/06/pid-theory-explained.html)