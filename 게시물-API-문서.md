
***

### 글 목록 조회 API

-   **URL**

    /blog

-   **Method:**

    `GET`

-   **URL Params**

    **Required:**

    None

-   **Data Params**

    None

-   **Success Response:**

    -   **Code:** 200
    -   **message:** OK

-   **Content:**

    ```
    {
       "message":"OK",
       "data":
       {
           "post_result":
           [
               {
                   "user_id":"1",
                   "content_id":"1636041204125",
                   "title":"some title",
                   "description":"some text",
                   "created_at":"2021. 11. 5. 오전 12:53:24",
                   "updated_at":"2021. 11. 5. 오전 12:53:27",
                   "commentCount":0
                },
                ...
            ]
        }
    }

    ```

***

### 글 목록 조회 API

-   **URL**

    /blog/:blogContentId

-   **Method:**

    `GET`

-   **URL Params**

    **Required:**

    blogContentId : String

-   **Data Params**

    None

-   **Success Response:**

    -   **Code:** 200
    -   **message:** OK

-   **Content:**
    ```
    {
        "message":"OK",
        "data":{
            "content_result":
            [
                {
                    "user_id":"1",
                    "content_id":"1636040676548",
                    "title":"some title",
                    "description":"some text",
                    "created_at":"2021. 11. 5. 오전 12:44:36",
                    "updated_at":null,
                    "commentCount":0
                }
            ]
        }
    }
    ```

***

### 글 작성 API

-   **URL**

    /blog

-   **Method:**

    `POST`

-   **URL Params**

    **Required:**

    None

-   **Data Params**

    - userId : String,
    - title : String,
    - description : String,
    - contentId : String,

-   **Success Response:**

    -   **Code:** 200
    -   **message:** OK

-   **Content:**
    ```
    {"message": "OK", "data": "1636040676548"}
    ```

***

### 글 수정 API

-   **URL**

    /update-blog

-   **Method:**

    `PUT`

-   **URL Params**

    **Required:**

    None

-   **Data Params**

    - title : String,
    - description : String,
    - blogContentId : String,

-   **Success Response:**

    -   **Code:** 200
    -   **message:** OK

-   **Content:**
    ```
    { "message": "OK" }
    ```

***

### 글 삭제 API

-   **URL**

    /blog/:blogContentId

-   **Method:**

    `DELETE`

-   **URL Params**

    **Required:**

    blogContentId : String

-   **Data Params**

    None

-   **Success Response:**

    -   **Code:** 200
    -   **message:** OK

-   **Content:**
    ```
    { "message": "OK" }
    ```
