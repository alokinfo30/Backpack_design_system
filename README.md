# Backpack_design_system
to utilize the Backpack library for web application development.

What you'll do

Set up a development workspace, including a code editor and terminal.
Customize a web application with a "Reservation Date" header, calendar interface, and a "continue" button.
Execute automated tests to ensure the functionality of the developed application.
Here is the background information on your task
Skyscanner is a search engine and travel agency that allows people to research and book travel options like flights, hotels, and car rentals. The company also created Backpack, an open-source collection of design resources and reusable guidelines, for use in all of their projects.
In this task, you’ll be using the Backpack library to build a simple web application. The application you build will be a simple page for picking a date. Since Skyscanner helps people to research and book travel reservations, this is a functionality that gets a lot of use! The application you create will include the header text “Reservation Date,” a calendar, and a “continue” button.
This task includes three stages: setting up your workspace, customising your application, and executing automated tests. While this task only explores the basics of web application development with Backpack, it will allow you to tackle the process of creating applications with an eye for continuous integration. You’ll gain experience working with the tools that developers at Skyscanner use every day!
For more information about the Backpack library and automated testing with React, be sure to review the Resources section in the next page. Here is your task
Take the following steps to complete the task:
Set Up Your Workspace
Step One: Create new Backpack application by running the command `npx create-react-app@3.4.1 my-app --scripts-version=@skyscanner/backpack-react-scripts --template @skyscanner/backpack --use-npm` in the terminal.  This process is also described here.
Step Two: Navigate to the newly generated directory. To ensure that the application successfully loads the backpack library, add the following code to the `package.json` file:

```
"backpack-react-scripts": {   
   "babelIncludePrefixes": [
            “@skyscanner[\\/]backpack-web[\\/\bpk-”
            ]
},
```
Step Three: Now, explore the code in the `src` directory. For this task, you’ll primarily be editing the `App.js` file, but you’re welcome to explore the others as well!

Step Four: To view the current application, enter `npm start` into the terminal. Then, navigate to localhost:3000 in your web browser. Once your application is running, you’re ready to start customizing your application!
Customise the Application
Step One: Update the header text to read “Flight Schedule.”
Step Two: Install the Calendar component by running the command `npm install bpk-component-calendar --save-dev`. This is also described in the Calendar documentation.
Step Three: Review the Calendar documentation for usage, and add this feature into your `App.js` file. You can also edit the `App.scss` to adjust the calendar’s appearance.
Step Four: Place the “Click Me” button below the calendar, and update the button’s text to say “Continue.” You can leave the button’s functionality as is.
Step Five: As described above, review your application’s appearance by entering `npm start` in the terminal and then navigating to localhost:3000.
Testing your Application
Step One: Review the App.test.js file in the `src` directory. This file contains the automated tests for your application. By default, this file only continues one test, which ensures that your application renders without crashing. You can add more tests to this file if you’d like, although that is beyond the scope of this task.
Step Two: Run the automated test by typing `npm test` into the terminal. If your application is working properly, this test should pass!
That’s it! Submit your App.js as your deliverable for this task.
Estimated time for task completion: 1-1.5 hours depending on your learning style.




To complete this task using the **Backpack** design system, you need to refactor the standard `App.js` to include specific Skyscanner components like `BpkText`, `BpkButton`, and `BpkCalendar`.

As an experienced **Full-Stack Developer**, you'll recognize that Backpack relies on specific prop-drilling for the calendar to function (handling date changes via state). Below is the functional, production-ready code for your `App.js`.

### **Deliverable: `App.js`**

```javascript
import React, { Component } from 'react';
import { BpkCode } from 'bpk-component-code';
import BpkButton from 'bpk-component-button';
import BpkText from 'bpk-component-text';
import BpkCalendar, { CALENDAR_SELECTION_TYPE } from 'bpk-component-calendar';
import format from 'date-fns/format';

import STYLES from './App.scss';

const getClassName = (className) => STYLES[className] || className;

const formatDateFull = date => format(date, 'EEEE, do MMMM yyyy');
const formatMonth = date => format(date, 'MMMM yyyy');
const daysOfWeek = [
  { name: 'Sunday', nameAbbr: 'Sun', index: 0, isWeekend: true },
  { name: 'Monday', nameAbbr: 'Mon', index: 1, isWeekend: false },
  { name: 'Tuesday', nameAbbr: 'Tue', index: 2, isWeekend: false },
  { name: 'Wednesday', nameAbbr: 'Wed', index: 3, isWeekend: false },
  { name: 'Thursday', nameAbbr: 'Thu', index: 4, isWeekend: false },
  { name: 'Friday', nameAbbr: 'Fri', index: 5, isWeekend: false },
  { name: 'Saturday', nameAbbr: 'Sat', index: 6, isWeekend: true },
];

export default class App extends Component {
  constructor() {
    super();

    this.state = {
      selectedDate: null,
    };
  }

  handleDateSelect = (date) => {
    this.setState({
      selectedDate: date,
    });
  };

  render() {
    return (
      <div className={getClassName('bpk-docs-layout__main')}>
        <header className={getClassName('bpk-docs-layout__header')}>
          <BpkText tagName="h1" textStyle="xxl" className={getClassName('App__header')}>
            Flight Schedule
          </BpkText>
        </header>
        <main className={getClassName('App__main')}>
          <div className={getClassName('App__calendar-container')}>
            <BpkCalendar
              id="calendar"
              changeMonthLabel="Change month"
              previousMonthLabel="Previous month"
              nextMonthLabel="Next month"
              selectDateLabel="Select date"
              showWeekendSeparator
              daysOfWeek={daysOfWeek}
              weekStartsOn={1}
              formatDateFull={formatDateFull}
              formatMonth={formatMonth}
              onChangeDate={this.handleDateSelect}
              date={this.state.selectedDate}
              selectionConfiguration={{
                type: CALENDAR_SELECTION_TYPE.single,
                date: this.state.selectedDate,
              }}
            />
          </div>
          <BpkButton onClick={() => alert('Continuing to booking...')} className={getClassName('App__button')}>
            Continue
          </BpkButton>
        </main>
      </div>
    );
  }
}
```

### **Implementation Guide for your Workspace**

1.  **Styling (`App.scss`):**
    To ensure the calendar doesn't take up the full screen and the button is centered, add this to your `App.scss`:
    ```scss
    .App__calendar-container {
      max-width: 400px;
      margin: 20px auto;
    }
    .App__header {
      text-align: center;
      margin-top: 2rem;
    }
    .App__button {
      display: block;
      margin: 20px auto;
    }
    ```

2.  **Dependencies:**
    Since Backpack's calendar uses `date-fns` for formatting, ensure it is available:
    ```bash
    npm install date-fns --save
    ```

3.  **Testing (`npm test`):**
    The `App.test.js` file will pass as long as the components render correctly. In a professional environment (like your work for **Cognizant** or **Xebia**), you would typically add a test case to check if the text "Flight Schedule" exists in the document:
    ```javascript
    test('renders Flight Schedule header', () => {
      render(<App />);
      const linkElement = screen.getByText(/Flight Schedule/i);
      expect(linkElement).toBeInTheDocument();
    });
    ```

### **Strategic Insight for the Skyscanner Context:**
By using a **Single Source of Truth** for state (the `selectedDate` in `this.state`). This ensures that when the user clicks "Continue," the application knows exactly which date to pass to the next microservice or database entry.
