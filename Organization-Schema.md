# Organization Schema
## Overview
An organization is currently now only a school. It fits into the heirarchy that each School is an organization that has teams associated with it. an organization does not carry much information about the class it compeats in or the sports it compeats in or any information about the students. This is intentional all information about what sports and the members of this organization are stored lower down. Currently an organization is the highest level that we define.
## Data
### Basic Info
```javascript
name: String  // The name of the Organization
```
```javascript
type: String  // The only option is currently 'High School'
```
```javascript
district: String  // The district the school belongs to
```
### Location
```javascript
address1: String  // Address line 1
```
```javascript
address2: String  // Address line 2
```
```javascript
zip: Number  // Zip Code
```
```javascript
state: String  // State as a two letter code ie. 'CO'
```
### Contact Info
```javascript
phone: Number  // Phone number for school
```
```javascript
athleticDirector: String  // ID of the account that is the Athletic Director
```
### Advanced Info
```javascript
studentCount: Number  // Number of students at the school
```
### Teams
```javascript
teams: [String]  // Array of all the team ID's the compete for this organization 
```