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


# `Tracks`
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

Comments
Upvotes
Bonus: Tags
Bonus: Search
