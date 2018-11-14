# Welcome to the timelogging wiki!
This is application that manage timers.

##  Timers can: <br />
`--transform into edit form`<br />
`--delete`<br />
`--start`<br />
`--stop`<br />
`--be dislayed in a list.`<br />
`--be persisted`<br />
`--be added to the list`<br />
<br />
##  The user storis are:<br />

`As a User I want the TimeLogging web page to be loaded in 3 sek from I enter the URL in Web browser until the page is ready for use in the Web Browser so that no one leaves without seeing the content <br />

`As a User I  want that it should take less than 3 sec from I activate  the create common until the create timer is displayed in the browser so that <br />
 
`As a User I want the Timers stored in the system be displayed in  the web browser after the TimedLoggings URL is entered in the web browser <br />

`As a User I want  that when I activates a create command and enter timer details a timer should be created and stored in the system so that <br />

.As a User I want that when I activates an update command and enter time logging details will the timer details be updated and the updated information is stored in the system <br />


`Cancel Timer Form`<br />
`Start Timer`<br />
`Stop Timer`<br />
`Display Timer`<br />
`Create Timer`<br />
`Display Timers`<br />

##  Classes<br />
The partision of code into classes and assosiations looks like this.<br />
![classes and assosiations](https://github.com/steinko/timelogging/blob/master/Application.PNG) <br />
`TimersDashboard: Parent conatiner`<br />
`EditableTimerslist: Displayd a list of timer containers`<br />
`Timer: Display a given timer`<br />
`TimerForm : Displays a given timer´s edit form`<br />
`ToggeavleTimerForm:Displayes a form to create a new timer`<br />
`TimerForm: Displayes a new timer's create form`<br />

