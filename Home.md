This is a screenshot of the ui project structure.

it's a simple mock data server created by json-server, I use it only when the backend API is not ready.

in API folder, it includes the request host and all the API url.

in chartFunction folder, it includes all the chart component created by d3 or highcharts, every chart is exported independently.

in the image folder ,it  is the snapshot for every dashboard use in the home page
in the layout folder, they are common components, I use event emitter from ‘events’ module for the event Publish/Subscribe. Why I use this node module, because in the beginning I think the project will be a simple demo, and it will not have many communication between different component. So I did not import the redux to deal with component status. So I have to use the local storage or event Emitter to handle the data communication cross the component or cross the page.

in the page  folder, it includes all the page view, it use the dashboard’s name or shot name for folder name, and about the login, we use the JSON-WEB-TOKEN. Backend will create a token when user login success, and send the encrypted token with some salt back to the frontend, frontend will storage it in browser’s local storage, and it will be attached in request header when frontend send a http request every time to verify the user’s login status. If failed, page will be redirected to the login page.

I use the react-router4. Common css, html template

Tool function,


