Welcome to the Game Lord Wiki!
===
 
# Menu

* [APIs](#apis)
    + [Response Code Explanation](#response-code-explanation)
    + [User Routes](#user-routes)
    + [Hangman Routes](#hangman-routes)

## APIs
=======================================================================

### Response Code Explanation
| Code    | Overview      |
|:-------:|:-------------:|
| 10[1-9] | Common Error  |
| 11[1-9] | User Error    |
| 12[1-9] | Game Error    |
| 13[1-9] | Hangman Error |

| Code    | MessageType               | Detail                    |
|:-------:|:-------------------------:|:-------------------------:|
| 101     | err_internal              | Internal Error            |
| 102     | err_missing_data          | Missing API Data          |
| 103     | err_invalid_data          | Invalid API Data          |
| 110     | user_success              | User Request Succeed      |
| 111     | err_duplicate_name        | Duplicate User Name       |
| 112     | err_user_not_exist        | User Name Doesn't Exist   |
| 113     | err_password_mismatch     | Password Mismatch         |
| 114     | err_login_token_mismatch  | Login Token Mismatch      |
| 115     | err_game_token_mismatch   | Game Token Mismatch       |
| 121     | err_game_not_exist        | Game Doesn't Exist        |
| 130     | hangman_success           | Hangman Request Succeed   |
| 131     | err_user_record_not_exist | User Record Doesn't Exist |

### User Routes
| Name      | Method | Pattern        | Notes              |
|:--------- |:------:|:-------------- |:------------------:|
| Signup    | POST   | /v1/signup     | get  `login_token` |
| Login     | POST   | /v1/login      | get  `login_token` |
| Logout    | POST   | /v1/logout     | lose `login_token` |
| LoadGame  | POST   | /v1/load_game  | get  `game_token`  |
| LeaveGame | POST   | /v1/leave_game | lose `game_token`  |

* About data format, plz see more at `gameLord` [Req/Resp](https://github.com/merryChris/gameLord/blob/master/types/api.go) file.


### Hangman Routes
| Name         | Method | Pattern                   |
|:------------ |:------:|:------------------------- |
| ListCategory | POST   | /v1/hangman/list_category |
| PickWord     | POST   | /v1/hangman/pick_word     |
| LoadStatus   | POST   | /v1/hangman/load_status   |
| Validate     | POST   | /v1/hangman/validate      |
| Reset        | POST   | /v1/hangman/reset         |

* About data format, plz see more at `hangman` [Req/Resp](https://github.com/merryChris/hangman/blob/master/types.go) file.