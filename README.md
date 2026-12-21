# Smart Greenhouse IoT Design

IoT and Smart Technologies, practice 1, variant 1. A design proposal for a 200 m² greenhouse with local climate control, telemetry and a remote dashboard.

```mermaid
flowchart LR
  Sensors["Temperature, humidity, light, soil moisture and CO₂"] --> Gateway["LoRaWAN gateway"]
  Gateway --> Edge["Edge controller"]
  Edge --> Actuators["Irrigation, ventilation, lights and heaters"]
  Edge --> Fog["Local data and alerts"]
  Fog --> Cloud["Remote history and reporting"]
```

## Equipment

| Equipment | Count | Location |
| --- | ---: | --- |
| DHT22 or DS18B20 temperature sensors | 4 | Perimeter |
| DHT22 air-humidity sensors | 4 | Perimeter |
| Capacitive soil-moisture sensors | 6 | Growing zones |
| BH1750 light sensors | 3 | Roof or ceiling |
| MH-Z19B CO₂ sensors | 2 | Plant level |
| Irrigation valve | 1 | Main water line |
| Fans | 2 | Wall or roof |
| LED grow lights | 8 | Above the beds |
| Heaters | 2 | Perimeter |
| LoRaWAN gateway, edge controller and local server | 1 each | Greenhouse and nearby equipment room |

## Processing and outages

The edge controller checks incoming data and applies local rules to irrigation, ventilation and heating. The design targets a response under 100 ms for those controls. A nearby server aggregates readings, keeps an event log and serves the local dashboard with a target response under one second. Cloud storage supports long-term reporting and remote access.

If the cloud connection drops, the edge controller keeps running its local rules. The nearby server saves readings in SQLite or InfluxDB, shows the outage on the dashboard and syncs the buffered data after reconnecting.

The design uses separate device credentials, TLS for MQTT and MFA for the control panel. Locked enclosures and access logs help protect the controller and gateway.

## Telemetry estimate

At one message per minute per stream, the 19 sensor streams and four actuator status streams produce 33,120 messages per day. Using four bytes per sensor value and two per actuator status gives about 121 KB of payload per day. Packet overhead and regional LoRaWAN airtime limits need a separate calculation for the actual network.

## References

- <https://www.itu.int/ITU-T/workprog/wp_item.aspx?isn=21309](https://www.itu.int/ITU-T/workprog/wp_item.aspx?isn=21309>
- <https://csrc.nist.gov/news/2025/secure-onboarding-of-iot-devices-to-networks](https://csrc.nist.gov/news/2025/secure-onboarding-of-iot-devices-to-networks>
- <https://www.enisa.europa.eu/publications/baseline-security-recommendations-for-iot](https://www.enisa.europa.eu/publications/baseline-security-recommendations-for-iot>
- <https://lora-alliance.org/resource-hub](https://lora-alliance.org/resource-hub>
- <https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html>
- <https://csa-iot.org/](https://csa-iot.org/>
- <https://qantecautomation.com/product/milesight-lorawan-gateway-ug63-915m/](https://qantecautomation.com/product/milesight-lorawan-gateway-ug63-915m/>
