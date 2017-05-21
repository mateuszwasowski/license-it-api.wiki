# Api

## USER


### GET api/User/Get
* All users list
* **Request:** -
* **Return:** List<UserModel>

### GET api/User/GetById/{id}
* get user by id
* **Request:** int id
* **Response:** ResponseModel<UserModel>

### POST api/User/Add
* add new user
* **Request:** [FromBody] UserModel
* **Response:** ResponseModel<UserModel>

### PUT api/User/Delete
* delete user (is_delete = false)
* **Request:** [FromBody] UserModel
* **Response:** ResponseModel<bool>


### PUT api/User/Edit
* edit user data (password change if password != null || password != "")
* **Request:** [FromBody] UserModel
* **Response:** ResponseModel<bool>