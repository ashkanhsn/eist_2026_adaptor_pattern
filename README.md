Adapter Pattern
One of your fellow students stepped on the Celsius thermometer at TUM, and it broke. Luckily, you just learned about the adapter pattern and know that the Fahrenheit thermometer is still intact. Therefore, you want to use your newly acquired knowledge to help your colleague out and get the Celsius display working again.

You have the following tasks:

 Create the class ThermoAdapter that implements ThermoInterface 2 of 2 tests passing
Make sure to add ThermoAdapter in the same package
 Add an association to FahrenheitThermo in ThermoAdapter 1 of 1 tests passing
Name the attribute thermo and make sure to instantiate it
 Implement the method in ThermoAdapter 2 of 2 tests passing
Delegate the method call to the FahrenheitThermo attribute thermo and convert the return value using the formula (tempF - 32.0) * 5.0 / 9.0
 Use ThermoAdapter to display the current temperature 1 of 1 tests passing
Replace the implementation of CelsiusThermo in TemperatureCurve with ThermoAdapter.




<img width="709" height="210" alt="Screenshot 2026-07-10 at 17 09 46" src="https://github.com/user-attachments/assets/fa4f7177-d836-427a-a1b3-192c77cdb0fe" />
