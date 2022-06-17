

# Project Objective
The purpose of this project is **Indoor positioning**.
## project Description

## PAAE
This project is done through Gachon University's sensor and wireless sensor class in 2022

# week 1 
(proposal set up and preliminary investigation)


What datas that we have to get?
> get AP datas using with access_points.table then calculate which Router is closest. The position and chosen Router would be saved in another table, readings.table.

***
## Progress
### Data Positioning
1. GET & LEARN DATA
- How to build a Fingerprinting database?
  - Discuss how to collect RSSI from peripheral APs



*Database name : wifip.db*
> table 1 name : access_points
> |building_id|ssid|mac_id|
> |---|---|---|
> |content1|content2|content3|
> |content1|content2|content3|
> |content1|content2|content3|

> table 2 name : readings
> |building_id|position_id|ssid|mac_id|rssi|
> |---|---|---|---|---|
> |content1|content2|content3|content4|content5|
> |content1|content2|content3|content4|content5|
> |content1|content2|content3|content4|content5|


2. Find LOCATION with dataset
- How to get information from the Fingerprinting survey?
  - KNN algorithm
  - result shows by using 'setText'


### (Primary) Team member
|Name     |  Part   | 
|---------|-----------------|
|[박준영](https://github.com/jyp9i7y)      |   Find the source and implement the app    |
|[채호기](https://github.com/harrythegreate) |     User interface    |
|[정지우](https://github.com/juicyjung) |     Firebase    |
|[현도연](https://github.com/vivi108) |    Data analysis   |


# week 2

## Progress
### Data Positioning
1. GET & LEARN DATA
> Component 디자인 2차 : + Locate Diagram
2. Find LOCATION with dataset
### Complementary points
- 자이로센서로 휴대폰 pitch,roll,yaw값 일정하게 유지 -> impossible
- 센서 추가: 고도값으로 층수 확인 ->고도센서 (기압센서)


# week 3 

## Progress
### Data Positioning
1. GET & LEARN DATA
> data 수집 ->최종 fingerprinting survey & Data Anlaysis for Firebase
2. Find LOCATION with dataset
### Complementary points
> Accuracy is not enough high
> Is Sensor values are meaningful?


# week 4 

## Progress
### Data Positioning
1. GET & LEARN DATA
> Data Preprocessing with python (Pandas, sqlite, numpy library)
> Data Storage In Firebase
2. Find LOCATION with dataset
### Complementary points
> Android SDK should be updated to use wifiManger frequently
