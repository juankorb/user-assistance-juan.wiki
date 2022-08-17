# Ergosense Telemetry Interface

{: .no_toc }
<details  open  markdown="block">
<summary>
Table of contents
</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

## Ergosense Device Overview
### Abacus
The Abacus performs three functions: Counting people, measuring environmental conditions, and communication.

The Abacus counts people moving in and out through the entrance of a room or area, using a Time of Flight directional sensor. The Abacus is mounted above the entrance and the data that is collected tells you how many people are in the room at any given time. Measuring room occupancy in this way not only indicates whether it is occupied at any given moment, but also what the actual utilization is against the room’s full capacity. This people counting function can also be applied to trigger event such as cleaning and sanitation activities, or notification of breach of people density in specific areas of a building.

The Abacus also measures environmental metrics such as ambient temperature, humidity, sound and light conditions, as well as air quality parameters including CO2 and TVOC levels.

The Abacus has a built-in communications module which enables it to relay data directly to the IoT.nxt Cloud. It can therefore operate completely independently and does not requiring any additional gateway functionality from other devices.

### Doc
The Doc has two main functions; measuring environmental conditions and communication.

​The Doc measures environmental metrics such as ambient temperature, humidity, sound and light conditions, as well as air quality parameters including CO2 and TVOC levels.

It also acts as the communications gateway between Pebble sensors and the IoT.nxt Cloud. Data collected via Pebble occupancy sensors is relayed to the Doc via a closed Bluetooth mesh network. This information as well as the environmental data collected by the Doc itself is streamed to the Solutions Hub at pre-determined intervals.

### Pebble

Pebbles are designed to specifically only detect human presence and will therefore not respond to the movement of other objects like chairs, vacuum cleaners, etc. It is placed underneath desks, and whist occupancy detection is extremely accurate, it is also completely anonymous and unintrusive. The **pebble** is also a bluetooth device that connect to the the **abacus** or **doc** and uses them as a gateway to send data.

```mermaid
graph LR
A[Pebble] -- Bluetooth --> B(Doc)
A -- Bluetooth --> C(Abacus)
B -- MQTT --> D{IoT.nxt MQTT Broker}
C -- MQTT --> D
D --> E(Ergosense V-Raptor Driver)
```

## Ergosense V-Raptor™ Driver (Direct)
The Ergosense driver supports 3 devices, the abacus, doc and pebble. These devices performs three functions: 
Counting people, measuring environmental conditions, and communications. The data is received via mqtt from the devices to the IoT.nxt MQTT Broker.

![Driver Details](\assets\images\walkthrough-guides\teltonika\image1_deviceselection.png)
{: .text-center }
{% include image-caption.html caption="Ergosense V-Raptor™ Driver" number=1%}


### Sample Data:
    080310E9B5FEEAA382131A080887ACA08B0648011A08088BACA08B0648011A080897ACA
> The above hex string will be decoded by using the ProtoBuff library in the driver

### Abacus Event Hex string from IoT.nxt MQTT Broker
In the header, there will be always 3 fields, out of which, the driver will be pulling the following
fields:
1. Field1 – type,
2. Field2 – address(device slNo),
3. time = 1;

From the body, the driver will be pulling the following properties:

4. event_type = 2;
5. lux = 3;
6. co2 = 4;
7. voc = 5;
8. mic = 6;
9. temp = 7;
10. humidity = 8;
11. in_count = 9;
12. out_count = 10;
13. aggregated_count = 11;

> NOTE – The device sl.no. is in the decimal, the driver will be converting it to the hexadecimal before it registered the devices into the gateway

The driver will be pulling the hex string message from the IoT.nxt MQTT broker which will be sent by the Ergosense driver, it will also be decoding the **Abacus** event hex message and pass the telemetry data into IoT.nxt cloud platform.

The following data properties will be sent to IoT.nxt cloud platform:

1. DeviceAddress,
2. DeviceType,
3. Timestamp,
4. Event_Type,
5. Lux,
6. CO2,
7. VOC,
8. MIC,
9. Temp,
10. Humidity,
11. InCount,
12. OutCount,
13. AggregatedCount.

>The routing key format will be as follows:
>1. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.address-VALUE,
>2. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.DeviceType-VALUE,
>3. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.TimeStamp-VALUE,
>4. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.EventType-VALUE,
>5. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.Lux-VALUE,
>6. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.CO2-VALUE,
>7. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.VOC-VALUE,
>8. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.MIC-VALUE,
>9. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.Temp-VALUE,
>10. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.Humidity-VALUE,
>11. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.InCount-VALUE,
>12. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.OutCount-VALUE,
>13. VFERGOSENSE.Abacus:Occupancy|DeviceAddress.AggregatedCount-VALUE.

### Doc Event Hex string from IoT.nxt MQTT Broker


The driver will be pulling the hex string message from the IoT.nxt MQTT broker which will be sent by the Ergosense driver, it will also be decoding the **Doc** event hex message and pass the telemetry data into IoT.nxt cloud platform.

The following data properties will be sent to IoT.nxt cloud platform:

1. DeviceAddress,
2. DeviceType,
3. Timestamp,
4. Event_Type,
5. Lux,
6. CO2,
7. VOC,
8. MIC,
9. Temp,
10. Humidity.

>The routing key format will be as follows:
>1. VFERGOSENSE.Doc:Environmental|DeviceAddress.address-VALUE,
>2. VFERGOSENSE.Doc:Environmental|DeviceAddress.DeviceType-VALUE,
>3. VFERGOSENSE.Doc:Environmental|DeviceAddress.TimeStamp-VALUE,
>4. VFERGOSENSE.Doc:Environmental |DeviceAddress.EventType-VALUE,
>5. VFERGOSENSE.Doc:Environmental |DeviceAddress.Lux-VALUE,
>6. VFERGOSENSE.Doc:Environmental |DeviceAddress.CO2-VALUE,
>7. VFERGOSENSE.Doc:Environmental |DeviceAddress.VOC-VALUE,
>8. VFERGOSENSE.Doc:Environmental |DeviceAddress.MIC-VALUE,
>9. VFERGOSENSE.Doc:Environmental|DeviceAddress.Temp-VALUE,
>10. VFERGOSENSE.Doc:Environmental|DeviceAddress.Humidity-VALUE.

### Pebble Event Hex string from IoT.nxt MQTT Broker
The driver will be pulling the hex string message from the IoT.nxt MQTT broker which will be sent by the Ergosense driver, it will also be decoding the **Pebble** event hex message and pass the telemetry data into IoT.nxt cloud platform.

The following data properties will be sent to IoT.nxt cloud platform:

1. Serial,
2. Occupancy,
3. Battery,
4. Time.

>The routing key format will be as follows:
>1. VFERGOSENSE.Pebble:Battery|DeviceAddress.address-VALUE,
>2. VFERGOSENSE.Pebble:Battery|DeviceAddress.DeviceType-VALUE,
>3. VFERGOSENSE.Pebble:Battery|DeviceAddress.TimeStamp-VALUE,
>4. VFERGOSENSE.Pebble:Battery|DeviceAddress.EventType-VALUE,
>5. VFERGOSENSE.Pebble:Battery|DeviceAddress.Battery-VALUE,
>6. VFERGOSENSE.Pebble:Battery|DeviceAddress.Occupancy-VALUE.

## Ergosense V-Raptor™ Driver (API)

The communication between the Vraptor driver and the ergosense servers can be set up in 2 ways.

1. They can push data to a http driver
2. A webhook can be set up to receive data

### Abacus/Doc Event JSON string from webhook
```json
{ 
"id": "272671975045092", 
"companyId": 1, 
"disabled": false, 
"endpoint": https://ergosense.io/, 
"active": true,
"floorId": 52, 
"floorName": null, 
"areaId": 172, 
"areaName": 
"Front Seats", 
"buildingId": 29,
 "buildingName": "Mobile passenger van", 
 "reportInto": 1817, 
 "desk": 1817, 
 "capacity": 0, 
 "type": 2, 
 "serial": 272671975045092,
  "timestamp": 1615187742, 
  "lux": 29, 
  "co2": 552, 
  "tvoc": 23, 
  "mic": 55, 
  "temp": 22, 
  "humidity": 38
   }
   ```
   ### Pebble Event JSON string from webhook
```json
{ 
"id": "269522277408507", 
"companyId": 1, 
"disabled": false, 
"endpoint": https://ergosense.io/, 
"active": true,
"floorId": 52, 
"floorName": null, 
"areaId": 172, "areaName": 
"Front Seats", 
"buildingId": 29, 
"buildingName": "Mobile passenger van", 
"reportInto": 1818, 
"desk": 1818, 
"capacity": 0,
 "type": 1, 
 "serial": 269522277408507, 
 "timestamp": 1615188342, 
 "occupancy": 1,
  "battery": 45
  }
  ```