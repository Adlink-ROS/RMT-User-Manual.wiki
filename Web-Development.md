Our web framework, [rmt_web_devkit](https://github.com/Adlink-ROS/rmt_web_devkit), implements the RMT server by using **Vue.js** for the frontend app, **FastAPI** for the backend server, and **RMT Library** for the communication middleware.

In the previous documents, we have introduced the RMT library and FastAPI. To customize the web UI and create your own frontend app based on our web framework, you have to learn Vue.js to know the architecture and how to program.

# Vue.js - The frontend

Here is the the online document for Vue.js:
- https://vuejs.org/v2/guide/

There are three parts you can firstly focus on if you are new to our web framework:

## Router

- [rmt_web_devkit/frontend/src/router/index.js](https://github.com/Adlink-ROS/rmt_web_devkit/blob/main/frontend/src/router/index.js)

In router/index.js, you can define the layout, add your new page to the router, so the frontend app will know how to access your pages.

For example, we've created a menu item called 'Robots', so the navigation bar will show the Robots item, and when users click the item, it will take users to the right URL path to access the web page.

## Views

- [rmt_web_devkit/frontend/src/views/robots/robots-index.vue](https://github.com/Adlink-ROS/rmt_web_devkit/blob/main/frontend/src/views/robots/robots-index.vue)

All the HTML and Javascript are written in the xxx.vue file. You can add some UI components like tables and buttons to this file, and define the click event for each components.

We also use some ready-to-use components from **Element**, for example, you can see the CPU and RAM usage are using progress bar to indicate the CPU and RAM load.

![](resource/web_percentage.png)

Check the Element official site to get more UI components:
- https://element.eleme.io/#/en-US/component/progress

## RESTful API Request

- [rmt_web_devkit/frontend/src/api/robots.js](https://github.com/Adlink-ROS/rmt_web_devkit/blob/main/frontend/src/api/robots.js)

You can create a RESTful API request and define them in the javascript files. Then the APIs defined in the the javascript can be imported to the vue files and used by the frontend app.

For example, we've created `fetchRobotList()` API for frontend app to send `/robots/discovery` RESTful reqeust to ask the backend server to get the robot list. Finally, the function we've implemented by using FastAPI in the backend server will handle the RESTful request.

# Web Development Notes

* Web login from another computer

    To login from different host PC, you have to change `VUE_APP_BASE_API` to the server IP instead of 127.0.0.1. The parameter is located at the file `rmt_web_devkit/frontend/.env.development`.

    ```bash
    VUE_APP_BASE_API = 'http://127.0.0.1:8080'
    ```

    If you use the docker container to run the RMT server, you can set the environmental variable and restart the RMT server.

    ```bash
    export VUE_APP_BASE_API='http://<YOUR_IP>:8080'
    rmt-server restart
    ```

* Change default connection port

    The frontend web page default uses port **9527** for HTTP connection. Please go to the file `frontend/vue.config.js` to change the port configuration:

    ```js
    const port = process.env.port || process.env.npm_config_port || 9527 // dev port
    ```

    The backend server default uses port **8080** for RESTful API. To change this port configuration, there are two files to be modified:

    - `backend/start_backend.sh`

        ```sh
        poetry run python app/main.py -i 0.0.0.0 -p 8080
        ```

    - `frontend/.env.development`

        ```js
        VUE_APP_BASE_API = 'http://127.0.0.1:8080'
        ```

* Change default username and password

    To change the default username and password of backend server, please modify the **fake_users_db** codes in the file `backend/app/app/core/security.py`

    For example, we can use `backend/app/app/core/hash_passwd.py` to hash my newpasswd like below picture:

    ![](resource/web_newpasswd.png)

    Once we get the new hashed password, we can copy it into the fake_users_db along with the *"newname"*.

    **Note**: There are two lines to be configured for the new username.

    ![](resource/web_fakedb.png)

