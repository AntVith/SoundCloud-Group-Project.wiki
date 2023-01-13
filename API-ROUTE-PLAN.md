# API-ROUTES
------------------------------------------------------------------------------------------------------
* ## SONGS:

* ### GET
* method: GET
* route: /
* body: none
______________________________
* RESPONSE:
* response status: 200
* body:
{
    "songs": [
        {
            username:
            song_title:
            genre:
            cover_photo:
            song_file:
        },
        {
            username:
            song_title:
            genre:
            cover_photo:
            song_file:
        }
    ]
}
------------------------------------------------------------------------------------------------------
* ### POST
* method: POST
* route: /user/{user.id}/new-song
* body:
{
    artist_id:
    song_title:
    genre:
    cover_photo:
    song_file:
}
----------------------------------------------
* RESPONSE:
* response status: 201
* body:
{
    song_title:
    genre:
    cover_photo:
    song_file:
}
------------------------------------------------------------------------------------------------------
* ### UPDATE:
* method:PUT
* route:/user/{user.id}/{song_id}/edit
* body:
{
    song_title:
    genre:
    cover_photo:
    song_file:
}
----------------------------------------------
* RESPONSE:
* response status: 201
* body:
{
    song_title:
    genre:
    cover_photo:
    song_file:
}
------------------------------------------------------------------------------------------------------
* ### DELETE:
* method: DELETE
* route: /user/{user.id}/{song_id}
* body: none
----------------------------------------------
* RESPONSE:
* response status: 200
* body: 'successfully deleted'

------------------------------------------------------------------------------------------------------
* ## COMMENTS

* ### GET
* method: GET
* route: /{song.id}/comments
* body: none
----------------------------------------------
* RESPONSE
* status: 200
* body:{
    comments: [
        {
            id:
            username:
            comment:
        },
         {
            id:
            username:
            comment:
        }
    ]
}
------------------------------------------------------------------------------------------------------
* ### POST
* method: POST
* route: /{song.id}/comments/new
* body:{
    song_id:
    user_id:
    comment:
}
----------------------------------------------
* RESPONSE
* status: 201
* body:
{
    id:
    song_id:
    user_id:
    comment:
}
------------------------------------------------------------------------------------------------------
* ### UPDATE
* method:PUT
* route:/{song.id}/comments/{comment.id}
* body:{
    {
    id:
    song_id:
    user_id:
    comment:
}
----------------------------------------------
* RESPONSE
* status: 201
* body:{
    id:
    song_id:
    user_id:
    comment:
}
------------------------------------------------------------------------------------------------------
* ### DELETE
* method:DELETE
* route: /{song.id}/comments/{comment.id}/delete
* body: none
----------------------------------------------
* RESPONSE:
* status: 200
*body: 'successfully deleted'

------------------------------------------------------------------------------------------------------
* ## LIKES

* ### GET
* method:GET
* route:/{song.id}/likes
* body:none
----------------------------------------------
* RESPONSE:
* status: 200
* body:{
    likes: [
        {
            song_id:
            user_id:
        },
        {
            song_id:
            user_id:
        }
    ]
}
------------------------------------------------------------------------------------------------------
* ### POST
* method:POST
* route: /{song.id}/likes/new
* body:{
    song_id:
    user_id:
}
----------------------------------------------
* RESPONSE:
* status:201
* body:{
        song_id:
        user_id:
}

------------------------------------------------------------------------------------------------------
* ## USER PAGE

* ### GET
* method:GET
* route:/user/{user.id}
* body:none
----------------------------------------------
* RESPONSE:
* status:200
* body:{
    user:{
        id:
        username:
        bio:
        cover_photo:
    },
    songs:[
        {
            song_title:
            genre:
            cover_photo:
            song_file:
        },
         {
            song_title:
            genre:
            cover_photo:
            song_file:
        }
    ]
}
------------------------------------------------------------------------------------------------------
* ### UPDATE
* method:PUT
* route:/user/{user.id}/update
* body:{
    username:
    bio:
    profile_photo:
}
----------------------------------------------
* RESPONSE
* status: 201
* body:{
    id:
    first_name:
    last_name:
    username:
    bio:
    proflie_photo:
    email:
}