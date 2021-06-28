# What is PID?
PID stands for Proportional, Integral, and Derivative. At a very basic level, it is designed to make a dependent variable as close to a target (or “set point”) as possible by altering an independent variable. In this case, the independent variable is the rotation input to the chassis, the dependent variable the gyro reading, and the set point the desired robot heading. The way that PID achieves this behavior is through its three parts:

### Proportional: 
this is the easiest to understand part of PID. It is the error, the difference between the dependent variable and the set point. The larger the error is in a specific direction, proportional moves in an opposite direction of the error (it is proportional to the error).
### Integral: 
the problem with proportional is that at a certain point, the proportional value will simply be too small to actually provide enough power to the motors to overcome the inertia of the robot’s motors at all, resulting in power being sent to the motors, but nothing actually happening and the PID stuck in a loop 1 or 2 degrees from the target value. To fix this, the Integral value is the sum of all previous error values. This solves the problem of the motors not having enough power, as the integral will sum until there is enough power to move the motors, but it also solves any inherent bias the robot might have (such as one motor having more friction than the others, causing the robot to tend towards a certain rotational direction), as as long as the robot is on average turning the same amount left as right, the integral will be close to 0 unless it is biased towards a certain side, in which case the integral will correct this.
### Derivative: 
the derivative is the final variable in a PID system. It is designed to oppose the proportional, so that the robot does not overcorrect to one side and then back again (doing so can result in an oscillating movement, as seen in the graph of proportional values over time to the right). The way derivative does this is by finding the slope of the proportional, by evaluating the (currentError - previousError) / deltaTime (where deltaTime is the difference in time between when the current error was found and when the previous error was found). This allows for the robot to not overcorrect to one side, allowing the proportional to be fast and responsive without overcorrecting.

The output of a PID function is each of these functions, divided by a certain value for each of them, which allows each part of PID to be assigned a weight.

# Coding a PID Controller:
The easiest way to code a PID Controller is to start with the P component, add the I component, and finally the D component. When you break it down like this, each element is actually fairly simple.

### Coding the P component:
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
1. calculated a `pComponent` that will be our `error * proportionalWeight`, since the pComponent is the weighted error
2. 