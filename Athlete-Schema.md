# Athlete Schema
## Overview
An Athlete is a child of a team that competes in events and game. All basic info is stored here, results will be stored elsewhere. 
## Data
### Basic Info
```javascript
firstName: String  // The athletes first name
```
```javascript
lastName: String  // The athletes last name
```
```javascript
birthday: Date  // The athletes birthday
```
```javascript
sex: Number  // The athletes sex, 0 = female, 1 = male
```
```javascript
hometown: String  // The athletes birthplace
```
```javascript
email: String  // The athletes email
```
### Athletic Info
```javascript
height: Number  // The athletes height in inches
```
```javascript
weight: Number  // The athletes weight in pounds
```
### Results
```javascript
results: [String]  // The athletes results by id value
```
### Results
```javascript
teams: [String]  // The teams by id the athlete belongs to
```
