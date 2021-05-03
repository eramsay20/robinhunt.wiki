&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 1. Login / Splash Page
- When users first land at the root domain and are not logged in, they are redirected to the login/splash page below
- Users will see fields to enter their email and password to login
- Users will have an option to sign up if they do not yet have an account that directs then to a sign up form instead
- Users will have an option to log in as a demo user

![Splash](https://github.com/eramsay20/robinhunt/blob/main/assets/splash_page.png?raw=true)

## 2. Home/Portfolio Page
- Once logged in, the user will be directed to a home page shown below
- The search bar embedded within the nav bar will use a 3rd part API to return valid asset tickers
- The user will be able to see their portfolio holdings, and a chart of their portfolio's historical performance(? stretch)
- Below the chart the user can view each of their portfolio items, showing for each the ticker, entry price, & volume
- The watchlist will render navlinks with tickers the user has previously added to their list
- Below portfolio holdings will be a dynamic list of market news via a Finnhub Market News API call (?STRETCH)

![Home](https://github.com/eramsay20/robinhunt/blob/main/assets/portfolio_page.png?raw=true)

## 3. Project Page
- The project page will house a table of assignable task as shown below
- The nav bar will replace the page title (i.e. Home) with the name/icon for the selected project page, but otherwise stays the same
- A button will be available to add a new task, which will show an empty row at the bottom of the project task table to complete. This 'row' will actually be a mini-form that accepts a title, assignee, and due date for a task and submits on clicking enter. 

![Project](https://github.com/eramsay20/relay/blob/master/assets/project_task_table.png?raw=true)

## 4. Task Modal
- When clicking on a task from a project's task table, a modal pops up on the righthand side like in the image below
- This modal will have options to complete/delete the task at the top
- It will show the details of the task, including a 'description' section that is hidden from the table summary
- Team members will have the ability to add/update/delete their own comments to the task from here

![Task](https://github.com/eramsay20/relay/blob/master/assets/task_modal.png?raw=true)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;