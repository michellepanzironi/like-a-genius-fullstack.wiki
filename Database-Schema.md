# Database Schema

# `Users`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>username</td>
      <td>string</td>
      <td>not null, unique</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>not null, unique</td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* index on :username, unique: true
* index on :email, unique: true

# `Artists`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* index on `name`

# `Songs`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>artist_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>lyrics</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>tag_id_1</td>
      <td>integer</td>
      <td>foreign key</td>
    </tr>
    <tr>
      <td>tag_id_2</td>
      <td>integer</td>
      <td>foreign key</td>
    </tr>
    <tr>
      <td>tag_id_3</td>
      <td>integer</td>
      <td>foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* `artist_id` references `artists`
* `tag_id_1` references `tags`
* `tag_id_2` references `tags`
* `tag_id_3` references `tags`
* index on `artist_id`
* index on `title`

# `Annotations`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>author_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>song_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>body</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* `author_id` references `artists`
* `song_id` references `songs`
* index on `title`

# `Comments`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>author_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>song_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>body</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* `author_id` references `users`
* `song_id` references `songs`


# `Upvotes`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>author_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>comment_id</td>
      <td>integer</td>
      <td>foreign key</td>
    </tr>
    <tr>
      <td>annotation_id</td>
      <td>integer</td>
      <td>foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* `comment_id` references `comments`
* `annotation_id` references `annotations`


# `Bonus: Tags`
<table>
  <thead>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>genre</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

* index on `genre`

# `Bonus: Search`
