`Note: Encoders need to be plugged directly into the roboRIO.`

## Initialization

You can instantiate an encoder by using the following statement:

`Encoder encoder = new Encoder(0, 1);`

(Instantiates on DIO Pins 0 and 1 with 4X Encoding)

***

## Decoding Types

The WPILib Encoder class can decode signals in 3 modes:

* 1X - Increments once/period (4 edges)
* 2X - Increments twice/period (2 edges)
* 4X - Increments four times/period (1 edge)

The mode defaults to 4X, and to decode signals a different way you have to make your initialization statement look like this:

`Encoder encoder = new Encoder(0, 1, false, Encoder.EncodingType.k2X);`

(Instantiates on DIO Pins 0 and 1 with 2X Encoding)

`Note: The Encoder class always uses seconds as a unit of time.`


***

## Parameter Configuration Methods

`encoder.setDistancePerPulse(4./256.);`

(Returns a distance of 4 for every 256 pulses)

`encoder.setMaxPeriod(.1);`

(Considers itself stopped after 0.1 seconds)

`encoder.setMinRate(10);`

(Considers itself stopped when rate < 10)

`encoder.setReverseDirection(true);`

(Reverses direction)

`encoder.setSamplesToAverage(5);`

(Averages its period measurement over 5 samples)

***

## Reading Information

`Note: Quadrature encoders measure relative distance and returned values will depend on the start position.`

`encoder.getDistance();`

(Returns distance traveled)

`encoder.getRate();`

(Returns rate of change of the encoder)

`encoder.getStopped();`

(Returns whether the encoder is stationary)

`encoder.getDirection();`

(Returns the direction the encoder last moved)

`encoder.getPeriod();`

(Returns the period of the encoder pulses)

`encoder.reset();`

(Resets the distance measure to zero)

