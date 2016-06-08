# Team Schema
## Overview
A team is the second highest level of organization under and organization. All organizations can have multiple teams, but each team can only have one organization. Organization is the parent and teams are the children. Teams are divided by sex. If a school has a multi gender sport such as swimming, track, and basketball for example, they will have a boys and a girls team for each. Teams contain the team results, athletes, and staff. 
## Data
### Basic Info
```javascript
name: String  // The name of the Team
```
```javascript
sex: Number,  // 0 = female, 1 = male
```
```javascript
stateClass: String,  // Class the team competes in, ie 5A
```
```javascript
organization: String,  // Parent organization
```
```javascript
staff: [String],  // All Staff
```
```javascript
players: [String],  // All athletes on the team
```
### Results
```javascript
results: [String]  // All team results
```