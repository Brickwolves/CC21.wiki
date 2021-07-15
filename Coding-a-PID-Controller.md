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
We still need to do a few more things to actually get PID working. First, we'll go into our Tele-Op and declare a PID variable where we've declared the rest of our variables:

```Java
@TeleOp(name="LAB 1: TeleOp", group="Iterative Opmode")
public class IterativeTeleOp extends OpMode {

    // Declare OpMode members.
    private ElapsedTime runtime = new ElapsedTime();
    private DcMotor demoMotor;
    private PID pid;
```

Then, in `init`, we'll actually instantiate