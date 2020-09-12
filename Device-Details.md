This page provides extra information about certain devices that may be helpful when setting them up.  

## Dimmer Light Switches

Sample Dimmer config, please substitute values from table as needed

```javascript
{
  "name": "Outside Office",
  "id": "XXXX",
  "key": "XXXXX",
  "type": "dimmer",
  "options": {
    "dpsOn": <X>,
    "dpsBright": <X>,
    "minVal": <X>,
    "maxVal": <X>
  }
}
```

| Model/Manufacturer  | On/Off Control DPS | Brightness Control DPS | Minimum Brightness Value | Maximum Brightness Value |
| ------------------- | ------------------ | ---------------------- | ------------------------ | ------------------------ |
| ceSmart WIFI Dimmer | 1 | 3 | 1 | 255 |


## Dehumidifiers

| Key | Value | Remarks |
|-----------------------------|-----------------------------|-----------------------------|
| Model/Manufacturer | Eurom Drybest 30/40 | 30 and 40 are identical except for their dehumidifying power |
| On/Off DPS | 1 |
| Mode DPS | 2  | 1: dehumidify, 2: laundry, 3: fan |
| Humidity measurement | 3 |
| Humidity setting | 4 | >= 30, <= 80 step size 5 |
| Fan speed | 6 | 1: low, 2: high |
| Child lock | 7 |
| Fan swing | 8 |
| Water tank status | 11 | 0: ok, 1: tank full, 2: tank removed |
| Timer | 106 | >= 0, <= 24 step size 1 |
| Pump | 107 |
| Defrosting | 108 |
| Temperature measurement | 110 |