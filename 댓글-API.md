
***

### 댓글 목록 조회 API

-   **URL**

    /blog/:blogContentId/comment

-   **Method:**

    `GET`

-   **URL Params**

    **Required:**

    blogContentId : String

-   **Data Params**

    blogContentId : String

-   **Success Response:**

    -   **Code:** 200

-   **Content:**

    ```
    {
        "message":"OK",
        "data":
        {
            "comment_result":
            [
                {
                    "comment_id":"1636042166038",
                    "content_id":"1636041204125",
                    "user_id":"1",
                    "text":"some text",
                    "created_at":"2021. 11. 5. 오전 1:09:26",
                    "updated_at":null
                }
                ...
            ],
            "sub_comment_result":
            [
                {
                    "content_id":"1636041204125",
                    "sub_comment_id":"sub1636042337249",
                    "comment_id":"1636042166038",
                    "user_id":"1",
                    "text":"some updated text",
                    "created_at":"2021. 11. 5. 오전 1:12:17",
                    "updated_at":null
                }
                ...
            ]
        }
    }
    ```

***

### 댓글, 답글 작성 API

-   **URL**

    /blog/:blogContentId/comment/:blogCommentId?

-   **Method:**

    `POST`

-   **URL Params**

    **Required:**

    -   blogContentId : String
    -   blogCommentId : String

-   **Data Params**

    -   userId : String
    -   commentText : String

-   **Success Response:**

    -   **Code:** 200

-   **Content:**

    ```
    {
        "message":"OK",
        "data":
        {
            "comment_result":
            [
                {
                    "comment_id":"1636042166038",
                    "content_id":"1636041204125",
                    "user_id":"1",
                    "text":"some text",
                    "created_at":"2021. 11. 5. 오전 1:09:26",
                    "updated_at":null
                }
                ...
            ],
            "sub_comment_result":
            [
                {
                    "content_id":"1636041204125",
                    "sub_comment_id":"sub1636042337249",
                    "comment_id":"1636042166038",
                    "user_id":"1",
                    "text":"some updated text",
                    "created_at":"2021. 11. 5. 오전 1:12:17",
                    "updated_at":null
                }
                ...
            ]
        }
    }
    ```

***

### 댓글, 답글 수정 API

-   **URL**

    /blog/:blogContentId/update-comment/:blogCommentId?

-   **Method:**

    `PUT`

-   **URL Params**

    **Required:**

    -   blogContentId : String
    -   blogCommentId : String

-   **Data Params**

    -   commentText : String
    -   subCommentId : String

-   **Success Response:**

    -   **Code:** 200

-   **Content:**

    ```
    {
        "message":"OK",
        "data":
        {
            "comment_result":
            [
                {
                    "comment_id":"1636042166038",
                    "content_id":"1636041204125",
                    "user_id":"1",
                    "text":"some text",
                    "created_at":"2021. 11. 5. 오전 1:09:26",
                    "updated_at":null
                }
                ...
            ],
            "sub_comment_result":
            [
                {
                    "content_id":"1636041204125",
                    "sub_comment_id":"sub1636042337249",
                    "comment_id":"1636042166038",
                    "user_id":"1",
                    "text":"some updated text",
                    "created_at":"2021. 11. 5. 오전 1:12:17",
                    "updated_at":null
                }
                ...
            ]
        }
    }
    ```

***

### 댓글, 답글 삭제 API

-   **URL**

    /blog/:blogContentId/comment

-   **Method:**

    `DELETE`

-   **URL Params**

    **Required:**

    -   blogContentId : String

-   **Data Params**

    -   deleteCommentId : String
    -   deleteSubCommentId : String

-   **Success Response:**

    -   **Code:** 200

-   **Content:**

    ```
    {
        "message":"OK",
        "data":
        {
            "comment_result":
            [
                {
                    "comment_id":"1636042166038",
                    "content_id":"1636041204125",
                    "user_id":"1",
                    "text":"some text",
                    "created_at":"2021. 11. 5. 오전 1:09:26",
                    "updated_at":null
                }
                ...
            ],
            "sub_comment_result":
            [
                {
                    "content_id":"1636041204125",
                    "sub_comment_id":"sub1636042337249",
                    "comment_id":"1636042166038",
                    "user_id":"1",
                    "text":"some updated text",
                    "created_at":"2021. 11. 5. 오전 1:12:17",
                    "updated_at":null
                }
                ...
            ]
        }
    }
    ```
