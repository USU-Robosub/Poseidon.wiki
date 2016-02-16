```C++
class IThruster {
public:
  virtual void initialize() = 0;
  virtual void thrust(int powerLevel) = 0;
}
```
```C++
class IThrustController {
public:
  virtual void goDirection(float forward, float strafe, float dive) = 0;
  virtual void faceDirection(float yaw) = 0;
}
```
```C++
class IThrusterFactory {
public:
    virtual std::shared_ptr<IThruster> createLeftForwardThruster() = 0;
    virtual std::shared_ptr<IThruster> createRightForwardThruster() = 0;
    virtual std::shared_ptr<IThruster> createLeftStrafeThruster() = 0;
    virtual std::shared_ptr<IThruster> createRightStrafeThruster() = 0;
    virtual std::shared_ptr<IThruster> createForwardDiveThruster() = 0;
    virtual std::shared_ptr<IThruster> createRearDiveThruster() = 0;
};
```
```C++
class IGyroscope {
public:
    virtual int16_t gyro_X() = 0;
    virtual int16_t gyro_Y() = 0;
    virtual int16_t gyro_Z() = 0;
}
```
```C++
// Not Finalized
class IAccelerometer {
public:
    virtual int16_t accel_X() = 0;
    virtual int16_t accel_Y() = 0;
    virtual int16_t accel_Z() = 0;
    virtual float temp() = 0;
    virtual void sleep() = 0;
    virtual void awake() = 0;
};
```
```C++
// Not Finalized
class ICompass {
public:
    virtual uint16_t X() = 0;
    virtual uint16_t Y() = 0;
    virtual uint16_t Z() = 0;
};
```
```C++
// Not Finalized
class IPressureSensor {
public:
    virtual bool initialize(uint8_t mode) = 0;
    virtual float readTemperature(void) = 0;
    virtual int32_t readPressure(void) = 0;
    virtual int32_t readSealevelPressure(float altitude_meters) = 0;
    virtual float readAltitude(float sealevelPressure) = 0;
};
```
```C++
class ImuSensor {
public:
    virtual tuple<float,float,float> getAccel() = 0;
    virtual tuple<float,float,float> getNormalVector() = 0;
    virtual tuple<float,float,float> getOrientation() = 0;
    virtual float getTemperature() = 0;
    virtual float getPressure() = 0;
}
```
```C++
class IImuFactory {
public:
    virtual std::shared_ptr<IPressureSensor> createPressureSensor() = 0;
    virtual std::shared_ptr<ICompass> createCompass() = 0;
    virtual std::shared_ptr<IAccelerometer> createAccelerometer() = 0;
};
```
```C++
class IPowerModule {
public:
  virtual void turnOnEscs() = 0;
  virtual void turnOffEscs() = 0;
}
```
```C++
class IPowerController {
public:
  virtual void turnOnEscs() = 0;
  virtual void turnOffEscs() = 0;
}
```
```C++
class ILogger {
public:
    virtual void info(const char message[]) = 0;
    virtual void warning(const char message[]) = 0;
    virtual void error(const char message[]) = 0;
}
```
```C++
class IHeadlights {
public:
    virtual void toggleLights();
}
```