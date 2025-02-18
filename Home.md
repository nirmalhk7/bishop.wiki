❓# Bishop

Bishop is a preemptive model personal assistant: it does not have the NLP bells and whistles like popular assistants out there, but it focuses more on understanding how your day would go and predicting where you would go next. 

## Objective
As humans we have predictable patterns in our day (maybe over a week, month or year). If one is able to predict where you would be in the next X minutes, one can integrate this knowledge with several different possibilities. For ex: if it sees that I regularly walk to the University in 30 minutes and reach there at 10AM, it can tell me about weather and traffic conditions at 9:20AM (just before I leave).

## Code Components
- Mobile App
  - Send precise location to our server regularly
  - Receive messages from Bishop backend
  - Integrate with a messaging service (Firebase Cloud Messaging?)
  - _Stack: React Native❓_
- InfluxDB
  - Trained time series information about coordinates
- ML Server
  - Includes a timeseries model predicting location in X minute intervals
  - _Stack: Python❓_
- Bishop Backend
  - Includes HTTP interface for InfluxDB
  - Includes integrations for several 'intelligences'
  - _Stack: TBD❓_

 