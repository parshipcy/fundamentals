# Facebook ER Model

## 1. Features and Use Case

The system should support these features:

1. A user has a profile and can view other users' profiles and become friends with them.
2. A user can create posts.
3. A post can contain text, images, and videos.
4. Users can like and comment on posts.

**In simple words:** We are designing a database for user profiles, posts, comments, likes, and friendships.

## 2. Steps to Create an ER Diagram

1. **Identify entity sets:** Find the main objects, such as User, Post, Comment, and Like.
2. **Identify attributes and their types:** Find the details stored for each entity, such as a user's name or a post's timestamp.
3. **Identify relationships and constraints:** Decide how entities are connected. Specify:
   - **Mapping cardinality:** 1:1, 1:N, N:1, or M:N.
   - **Participation:** Total or partial.

## 3. Entity Sets

| Entity set | What it represents |
|---|---|
| `User_Profile` | A user's account/profile. |
| `User_Post` | A post created by a user. |
| `Post_Comment` | A comment made on a post. |
| `Post_Like` | A like made on a post. |

## 4. Attributes and Their Types

### 4.1 User_Profile

| Attribute | Type / meaning |
|---|---|
| `username` | Key attribute. |
| `name` | Composite attribute: can be split into `first_name` and `last_name`. |
| `email` | Multivalued attribute. |
| `password` | Simple attribute. |
| `contact_no` | Multivalued attribute. |
| `DOB` | Date of birth. |
| `age` | Derived attribute, calculated from DOB. |

**Example:** If DOB is 10 May 2004, age can be calculated from the date of birth. It is usually better to derive age instead of storing a value that becomes outdated every year.

### 4.2 User_Post

| Attribute | Type / meaning |
|---|---|
| `post_id` | Key attribute. |
| `text_content` | Text written in the post. |
| `image` | Multivalued: a post may contain multiple images. |
| `video` | Multivalued: a post may contain multiple videos. |
| `created_timestamp` | When the post was created. |
| `modified_timestamp` | When the post was last modified. |

### 4.3 Post_Comment

- `post_comment_id` - key attribute.
- `text_content` - the comment text.
- `timestamp` - when the comment was made.

### 4.4 Post_Like

- `post_like_id` - key attribute.
- `timestamp` - when the like was made.

## 5. Relationships and Cardinality

| No. | Relationship | Cardinality | Explanation |
|---:|---|---|---|
| 1 | `User_Profile` - `friendship` - `User_Profile` | M:N | One user can be friends with many users, and a user can have many friends. This is a recursive relationship because `User_Profile` participates on both sides. |
| 2 | `User_Profile` - `posts` - `User_Post` | 1:N | One user can create many posts; each post is created by one user. |
| 3 | `User_Profile` - `can` - `Post_Like` | 1:N | One user can make many like records; each like record is made by one user. |
| 4 | `User_Profile` - `comments` - `Post_Comment` | 1:N | One user can write many comments; each comment is written by one user. |
| 5 | `User_Post` - `has` - `Post_Comment` | 1:N | One post can have many comments; each comment belongs to one post. |
| 6 | `User_Post` - `has` - `Post_Like` | 1:N | One post can have many like records; each like record belongs to one post. |

## 6. Participation Constraints

Participation tells us whether an entity must take part in a relationship.

- **Total participation:** Every entity in that entity set must participate in the relationship. It is shown by a **double line**.
- **Partial participation:** Participation is optional. It is shown by a **single line**.

Examples for this facebook model:

- A user can exist without creating a post, so `User_Profile` can have partial participation in `posts`.
- A post must have an author, so `User_Post` has total participation in `posts`.
- A comment must be connected to a user and a post, so `Post_Comment` participates in both `comments` and the post's `has` relationship.
- A like record must be connected to a user and a post, so `Post_Like` participates in both `can` and the post's `has` relationship.
- A user does not have to have friends, comments, or likes, so participation on the `User_Profile` side of those relationships can be partial.

## 7. Complete Facebook ER Overview

The figure below puts the entity sets, attributes, and relationships from the sections above into one Facebook ER diagram.

![Facebook ER diagram](assets/facebook-er-diagram.png)

**What the diagram shows:**

- **Entities:** `user_profile`, `user_post`, `post_comment`, and `post_like`.
- **User ↔ User:** `friendship` is M:N and recursive - a profile can be friends with many other profiles.
- **User ↔ Post:** `Posts` is 1:N - one user creates many posts; each post has one author.
- **User ↔ Comment / Like:** `comments` and `can` are both 1:N - one user can write many comments and make many likes; each comment or like belongs to one user.
- **Post ↔ Comment / Like:** both `has` relationships are 1:N - one post can have many comments and many likes; each comment or like belongs to one post.
- **Attribute notation in the sketch:** underlined oval = key (`username`, `Post_id`, `Post_cmt_id`, `Post_like_id`); dashed oval = derived (`age`); double oval = multivalued (`Contact`, `email`, `image`, `video`); composite `Name` splits into `First` and `Last`.

## 8. Important ER Diagram Symbols

| Symbol in Chen notation | Meaning |
|---|---|
| Rectangle | Strong entity |
| Double rectangle | Weak entity |
| Oval | Attribute |
| Underlined attribute | Primary key |
| Double oval | Multivalued attribute |
| Dashed oval | Derived attribute |
| Oval with sub-ovals | Composite attribute |
| Diamond | Relationship |
| Double diamond | Identifying relationship for a weak entity |
| Double line | Total participation |
| Single line | Partial participation |
| Triangle | IS-A / specialisation-generalisation |
