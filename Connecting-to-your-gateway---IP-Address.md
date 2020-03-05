You may require to find the IP address of your gateway.


# IP Less Method
As standard the gateway should be able to be accessed from a Desktop computer.

For Windows navigating to [http://iotloragateway](http://iotloragateway) in your web browser should work.

For Linux & Mac navigating to [http://iotloragateway.local](http://iotloragateway.local) in your web browser should work.

# IP Method
If you are using a device that doesn't support one of the protocols mentioned above, or have multiple gateways on a network you may require to find the actual IP address of the device.

## Fing App
One of the easiest methods of by using an app called Fing, Fing scans the network for devices on it and reports back the IP & Mac addresses of them and is available for Android & iOS from [https://www.fing.com/products/fing-app](https://www.fing.com/products/fing-app).

Once installed launch the app and perform a scan you should see a list of devices and want to look for the one with the name IOTLORAGATEWAY.

**Mac Address:** 
If you cannot see the host name there may be another issue, however if you see un-named devices on the network that begin with the following Mac Addresses then these might be the gateway.

Raspberry Pi HAT Gateways Known Mac Ranges begin with: 
* DC:A6:32
* B8:27:EB

Nebra Smart Gateways Known Mac Ranges begin with:
* F0:4C:D5

You can see in this photo that we found our smart gateway on IP Address 192.168.0.183

![](https://github.com/PiSupply/iot-lora-image/raw/master/Documentation%20Images/Fing.png)

## Router Method

## 