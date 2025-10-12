# Roadside GNSS Aided Multi-Sensor Integrated Positioning for Vehicle Positioning in Urban Areas 

This repo will contains the data of  our submitted paper: **Roadside GNSS Aided Multi-Sensor Integrated Positioning for Vehicle Positioning in Urban Areas** . It is part of the project [V2X Cooperative Navigation](https://sites.google.com/view/v2x-cooperative-navigation).

## News

**10 Oct 2025**: The onboard and roadside GNSS data is online!

**16 June 2025**: We are pleased to share that our paper has been accepted to IEEE IROS 2025. We are currently organizing our data and will be releasing it soon!


<p align="center">
  <img width="65%" src="img/system_overview.png">
</p>

## Videos:
Checkout our demo at [Video Link](https://youtu.be/m1f1YiqZQBs) 
<p align='center'>
<a href="https://youtu.be/m1f1YiqZQBs">
<img width="65%" src="/img/demo.gif"/>
</a>
</p>

## Sensor Setup
<p align="center">
  <img width="712pix" src="img/sensor_setup.png">
</p>

### Synchronization
PTP time synchronization with the GPS source is performed on our vehicle platform while PTP time synchronization with the GPS source is conducted on the RSI side.

## Dataset Details
The dataset is released as rosbag and the RINEX files. 

### Dynamic Data
| name | duration | size | link | 
| :--: | :------: | :--: | :--: |
| vehicle_data_20240312 | 240s | 3.0 GB | [ROSBAG](https://www.dropbox.com/scl/fi/zs47pwwlqsmy4zhqqso17/vehicle_data_20240312.bag?rlkey=c7jkqlsbcahjj3v8u0u5c8dg8&st=p08znh81&dl=0), [onboard GNSS](https://www.dropbox.com/scl/fi/3dwrbxenf8liqbdl1l42g/onboard_gnss.obs?rlkey=dhr7q0a2mbt2bb29n6vs0gdt8&st=vs5h2dxy&dl=0), [GT](https://www.dropbox.com/scl/fo/ge71jwjc1adu1zih1gn99/AOaRj7gDkGtpa_n3s8RLJn4?rlkey=0t6ghp4kky6xpc3j1wugn3ram&st=yardhm86&dl=0)|

The topics within the rosbag are listed below:
| topic | type | frequency | description |
| :---: | :--: | :-------: | :---------: |
| /velodyne_points | sensor_msgs/PointCloud2 | 10Hz | Velodyne_HDL32 |
| /imu/data | sensor_msgs/Imu | 400Hz | IMU |

You can download the the Ephemeris data and base station data, e.g. [SatRef](https://www.geodetic.gov.hk/en/rinex/downv.aspx) from Hong Kong Lands Department 

Roadside GNSS
| name | ECEF pose | format |  link | 
| :--: | :------: | :--: | :--: |
| RSG_roundabout | -2419291.03945686, 5379767.41084528, 2417936.40088097 [location](https://maps.app.goo.gl/5gmkvTEvXV4U8aoY8) |RINEX | [Data](https://www.dropbox.com/scl/fi/36epm3zh9cjeedynbsige/RSG_roundabout.obs?rlkey=mm3yco66ygmzwjpnki391n4tz&st=lwlweegg&dl=0)|
| RSG_west | -2419085.76173037, 5379830.19064999, 2417999.69461309 [location](https://maps.app.goo.gl/PQLComrK1JYVhrFy7) |RINEX | [Data](https://www.dropbox.com/scl/fi/yu1dzyhh7r4f0ydosh1wt/RSG_west.obs?rlkey=8iqy7i90t9pqd1q54bz1ufyu4&st=82w2ge9j&dl=0)|


### Static Data

| name | duration | ECEF pose | format |  link | 
| :--: | :------: | :------: | :--: | :--: |
| onboard | 3-hour |-2419083.1267, 5379829.3278, 2418000.2916 [location](https://maps.app.goo.gl/5FTZYVNuGK3n6ZdG8) |RINEX | [Data](https://www.dropbox.com/scl/fi/088f3kww5w3e1mkwc0rnp/rover_3h.obs?rlkey=isgxtrc1xkxcsnbbm9lb0h6jo&st=ngekjf2n&dl=0)|
| RSG_west| 3-hour|  -2419085.3593, 5379829.9798, 2417999.3844 [location](https://maps.app.goo.gl/PQLComrK1JYVhrFy7) |RINEX | [Data](https://www.dropbox.com/scl/fi/7r86wuagb5lhi1rvcvt6l/roadside_3h.obs?rlkey=yyxgbowe7aq22u6hkc68a2xyg&st=e05oodrx&dl=0)|

## Run data 

1. Regarding the dynamic data, you can run the baseline based on the [GLIO](https://github.com/XikunLiu-huskit/GLIO) and this [config](config/config_urban_sc_0312_GLIO.yaml)

2. Regarding the static data, you can evaluate based on [RTKLIB](https://github.com/rtklibexplorer/RTKLIB), [GraphGNSSLib](https://github.com/weisongwen/GraphGNSSLib) and [GICI](https://github.com/chichengcn/gici-open)

## Acknowledge
The authors would like to express their thanks to Xikun Liu from PolyU and Alpamys Urtay from ASTRI for their kind help in this research. Thanks for [GLIO](https://github.com/XikunLiu-huskit/GLIO) (Liu, X., Wen, W., & Hsu, L. T. (2023). Glio: Tightly-coupled gnss/lidar/imu integration for continuous and drift-free state estimation of intelligent vehicles in urban areas. IEEE Transactions on Intelligent Vehicles.)
