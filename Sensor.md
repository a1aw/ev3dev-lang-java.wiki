First of all, again, you have to create a ```LegoPort``` for you sensor, mentioned in [LegoPort](https://github.com/mob41/ev3dev-lang-java/wiki/LegoPort)

```java
LegoPort port = new LegoPort(LegoPort.INPUT_1); //Input 1 is sensor port 1
```

## Touch Sensor
1. Import the TouchSensor class
    
    ```java
    import ev3dev.hardware.sensors.TouchSensor
    ```
    
2. Create a touch sensor instance and play with it.
    
    ```java
    TouchSensor touch = new TouchSensor(port);
    while(true){
        if (touch.isPressed()){
            System.out.println("Pressed!");
        }
    }
    ```
    
## Color Sensor
1. Import the ColorSensor class
    
    ```java
    import ev3dev.hardware.sensors.ColorSensor
    ```
    
2. Create a touch sensor instance and play with it.
    
    ```java
    ColorSensor color = new ColorSensor(port);
    //...further more later. 
    ```