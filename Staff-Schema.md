# Staff Schema
## Overview
Staff is the lowest form of organization for an organization. Staff are accounts for those who are associated with the team but who do not compete in events. The staff have basic profile information and then contain an array of positions. These positions contain a Title of the position along with the team that that position is fulfilled. 
## Data
### Basic Info
```javascript
firstName: String  // The staffs first name
```
```javascript
lastName: String  // The staffs last name
```
```javascript
email: String  // The staffs email address
```
```javascript
birthday: Date  // The staffs birthday
```
```javascript
sex: Number  // 0 = female 1 = male
```
### Position
```javascript
positions: [String]  // Ids of all the positions the staff works
```