# Data Modeling: Sort Out the Models and Relationships, and the Actions Follow

> This is the second article in the "Learn System Design" series. Article 01 established that, underneath it all, system design comes down to four things: model, action, interaction, and constraint. This article drills into the most abstract of those layers: pure data modeling. We're only talking about "what things exist, how they relate, and what you can do to them," and not touching questions like "should this data live in PostgreSQL or DynamoDB." Where storage lives is the subject of article 03.

---

## 1. What a Model Is

"Modeling" sounds mysterious, but it just means answering three very plain questions:

- What "things" exist in the system? These things are called **entities**.
- What information does each thing carry? That information is made of **attributes**.
- What's the relationship between one thing and another? That's called a **relationship**.

Entities are basically the **nouns** in the problem statement. For a "design a blogging system" question, users, posts, and comments are all entities. An entity is a "class" of thing (all users), and one concrete sample of it (the user John Smith) is called an instance. Attributes are the fields attached to an entity: a user has a nickname and an email, a post has a title and a body.

This article has one throughline: **list the entities first, then nail down the relationships, and a model takes shape; once the model takes shape, the actions you can perform on it almost grow on their own.** Relationships might sound like they could be infinite in variety, but in practice there are only three: one-to-one, one-to-many, and many-to-many. Get these three right, and modeling is more than half done.

At this level we only draw ER diagrams (Entity Relationship Diagrams) to express "which entities, what relationships." No architecture diagrams, no specific database mentioned, and no worrying about performance yet.

---

## 2. There Are Only Three Kinds of Relationships

**One-to-one (1-1).** At most one instance of A corresponds to one instance of B, and vice versa. One-to-one relationships deserve the most suspicion, because they're often a signal that you've split something that should be a single entity into several. Take User and Profile: if every User has exactly one Profile, every Profile belongs to exactly one User, and their lifecycles are tied together (once a User is deleted, the Profile has no reason to exist), then they're actually **the same entity** and should be merged. The cases where it genuinely makes sense to keep a one-to-one relationship split are rare, and usually need a clear justification, like a field that's unusually large and rarely accessed and worth storing separately, or the need for access isolation. Without such a reason, your first instinct on seeing a one-to-one relationship should be "can this be merged into one?"

**One-to-many (1-many).** One instance of A corresponds to multiple instances of B, while each instance of B belongs to only one A. Users and the posts they write, orders and order line items, folders and files, all fall into this category. The test is simple: "can one A have multiple Bs? Can one B belong to only one A?" If both answers are "yes," it's one-to-many. In the model, the "many" side remembers the identity of the "one" side (it stores a reference pointing back), not the other way around. One-to-many is the most frequently occurring relationship in modeling.

**Many-to-many (many-many).** One instance of A corresponds to multiple Bs, and one instance of B also corresponds to multiple As. Students and courses is the classic example: one student takes many courses, one course is taken by many students. You can't connect two entities directly in a many-to-many relationship; you have to introduce a **junction entity** in between, splitting it into two one-to-many relationships. More importantly, this junction entity is often not just a hollow shell: it tends to grow its own attributes (enrollment date, grade, status), and once it carries attributes, it's a legitimate first-class entity, not just a "join table."

Looking at these three relationships together reveals a pattern: **many-to-many always ends up split into two one-to-many relationships, with a junction entity sandwiched in the middle.** So the only real judgment call you need to make is "is this one-to-one or one-to-many," and many-to-many is really just a composition of one-to-many. That's why fully internalizing these three relationships as a beginner will serve you for a long time.

---

## 3. Once the Model Is Set, Actions Follow

Once entities and relationships are laid out correctly, "what can you do to them" (actions) grows out almost mechanically. In plain terms, actions are CRUD, or broken down further, five operations:

| Action | English | Effect |
|-----|------|------|
| Create | Create | Add a new instance |
| Read | Read | Fetch one instance by id |
| List | List | Fetch a batch of instances matching some criteria |
| Update | Update | Modify one instance |
| Delete | Delete | Remove one instance |

On top of this, there's another dimension: **acting on one at a time, versus acting on a batch at once.** Changing one user's nickname, versus "marking a batch of orders as shipped in one go," are two different kinds of actions; the latter is a batch operation.

Relationships also derive additional actions on their own. A one-to-many relationship gives you "list all children under a given parent," like listing all of a user's posts. The junction entity in a many-to-many relationship gives you "create an association" and "remove an association," like enrolling in and dropping a course. You don't need to invent these actions out of thin air; the relationships hand them to you directly.

This is the most satisfying part of data modeling: **actions aren't designed, they're the shadow of the model.** Get the entities and relationships right, and CRUD surfaces on its own, including which operations are batch operations and which are derived from relationships. This is the real meaning behind article 01's line, "once the model comes out, and the actions come out, most of the problem is solved."

One boundary needs to be made explicit: this article only shows you how actions grow out of the model. How to organize these actions into a real set of APIs, how to name them, what the requests and responses look like, and how to cut the right granularity, that's for article 05 to unpack as part of the full problem-solving framework. This article stops right where the actions surface.

Below are three case studies, ranked from easier to harder, each starring one-to-one, one-to-many, and many-to-many respectively. Each case follows the same routine: list the entities (the model) first, then determine the relationships, then see how the actions grow out. I'll **give you the final answer directly** without walking through trial and error, so you can see clearly what a good model looks like.

---

## 4. Case One: E-Commerce User and Address, Two Different Fates for One-to-One, Plus a One-to-Many

An easier tier, but with a bit more going on than "one lonely entity." The problem: "design an e-commerce user module. Users can register and log in, edit their profile and settings, manage multiple shipping addresses, and complete identity verification."

**Entities.** Pull out the nouns first: account, profile, settings, shipping address, identity verification info. But don't rush to build one entity per noun; look at the relationships before deciding.

**Relationships.** Account, profile, and settings are all strictly one-to-one, their lifecycles are tightly bound, and there's no reason to store them separately, so they merge into a single User entity. Shipping address is different: one user has multiple addresses, and one address belongs to only one user, so this is one-to-many, and Address must be its own entity. RealNameAuth (identity verification) is also one-to-one with the user, but this time there's a reason to keep it separate: it holds sensitive fields like a government ID number, is accessed extremely rarely, and might need separate encryption and authorization. So while both are one-to-one, one should be merged and the other deliberately kept apart. The deciding factor is never "is it one-to-one," but "is there a reason for it to exist on its own."

```mermaid
erDiagram
USER ||--o{ ADDRESS : "has"
USER ||--|| REALNAME_AUTH : "corresponds to"
USER {
int id
string username
string password_hash
string nickname
string language
}
ADDRESS {
int id
int user_id
string receiver
string phone
string detail
bool is_default
}
REALNAME_AUTH {
int user_id
string id_card_no
string real_name
string status
}
```

**Actions.** User gets a standard set of CRUD operations. Address gets a standard set of CRUD, plus a one-to-many-derived "list all addresses for a given user," and a business-level action "set as default address" (fundamentally an Update). RealNameAuth, being one-to-one, essentially only has submission (Create) and checking verification status (Read). Here you can already see the distinction between "acting on one versus acting on a batch": editing one address is a single Update, while "mark all of this user's old addresses as non-default" is a batch Update in one go.

In one line: don't blindly merge one-to-one relationships; ask first whether there's a reason to keep it separate. If there's a reason, split it; if not, merge it.

---

## 5. Case Two: E-Commerce Orders, a Many-to-Many Hidden Inside a One-to-Many Skeleton

A medium-difficulty problem. "Design an order placement feature: a user places an order, one order can contain multiple products, and for each product you need to record the quantity and the unit price at the time of purchase."

**Entities.** User, Order, Product, and one that beginners most often miss: OrderItem (the order line item).

**Relationships.** One user has multiple orders, and an order belongs to only one user, so User to Order is one-to-many. The tricky part is Order and Product: one order contains multiple products, and one product also appears in many orders, which is **many-to-many**. You can't connect a many-to-many relationship directly; split out a junction entity, OrderItem, turning it into two one-to-many relationships (one order has many lines, one product appears in many lines). And OrderItem is by no means a hollow shell: the two attributes, quantity and unit price at the time of purchase, belong neither to the order as a whole nor to the product itself; they belong to the fact that "this order purchased this product." The unit price at time of purchase especially matters, because if the product's price goes up tomorrow, the price recorded in historical orders shouldn't change with it, so it has to be frozen on OrderItem. This is the textbook reason a junction entity carries its own attributes.

```mermaid
erDiagram
USER ||--o{ ORDER : "places"
ORDER ||--o{ ORDER_ITEM : "contains"
PRODUCT ||--o{ ORDER_ITEM : "is purchased as"
USER {
int id
string username
}
ORDER {
int id
int user_id
string status
datetime created_at
}
PRODUCT {
int id
string name
decimal current_price
}
ORDER_ITEM {
int id
int order_id
int product_id
int quantity
decimal unit_price_snapshot
}
```

**Actions.** User, Order, and Product each get their own CRUD. Placing an order is fundamentally "create one Order, and simultaneously create multiple OrderItem rows," a classic batch Create. The one-to-many relationships derive "list all orders for a given user" and "list all lines for a given order"; the Product side derives "which orders has this product been purchased in" (list OrderItem by product_id). You'll notice that the requirements in the problem statement, "purchase multiple products, record quantity and unit price," land precisely on the OrderItem junction entity and its batch creation.

In one line: a model that looks like it's one-to-many everywhere often has a many-to-many relationship hiding inside it, and the tell is "an attribute that only makes sense attached to the combination of the two."

---

## 6. Case Three: Social Following and Likes, Many-to-Many With a Self-Reference Twist

A harder tier, where the challenge is that there are two many-to-many relationships, and one of them is self-referential. "Design a social product: users can follow each other, post, and like posts."

**Entities.** User, Post. Following and liking might look like actions at first glance, but each connects two entities and also needs to record when it happened, so they have to become entities: the Follow relationship, and Like.

**Relationships.** User and Post: one user creates multiple posts, and a post belongs to only one author, so it's one-to-many. Liking: one user likes multiple posts, and one post gets liked by multiple users, so it's many-to-many, with Like as the junction entity (carrying a like timestamp). The trickiest is following: a user follows other users, one user follows many people and is also followed by many people, this is a many-to-many relationship of User **with itself**, called a self-referential many-to-many. The Follow junction entity has two foreign keys both pointing to User: one is the follower, follower_id, and the other is the person being followed, followee_id, and the direction can't be reversed; me following you doesn't mean you're following me.

```mermaid
erDiagram
USER ||--o{ POST : "publishes"
USER ||--o{ LIKE : "likes"
POST ||--o{ LIKE : "is liked"
USER ||--o{ FOLLOW : "as follower"
USER ||--o{ FOLLOW : "as followee"
USER {
int id
string username
}
POST {
int id
int author_id
text content
datetime created_at
}
LIKE {
int user_id
int post_id
datetime created_at
}
FOLLOW {
int follower_id
int followee_id
datetime created_at
}
```

**Actions.** User and Post each get their own CRUD. Liking is a Create on Like, unliking is a Delete; following is a Create on Follow, unfollowing is a Delete. The self-referential many-to-many derives two list actions in different directions, and they need to be kept distinct: listing Follow by follower_id gives "who I follow," while listing Follow by followee_id gives "who follows me," two different actions. On the liking side, it derives "who has liked this post" and "which posts have I liked." None of these actions were forced into existence; they all pop out automatically once the relationships are laid out correctly.

In one line: many-to-many doesn't only happen between two different entities; an entity can also be many-to-many with itself. Once you identify the junction entity and get the direction of the foreign keys straight, self-referential many-to-many is no longer mysterious.

---

## 7. Summary

Let's wrap this article up in three sentences:

- Modeling is just answering three questions: what entities exist, what attributes does each entity have, and what relationships exist between entities.
- There are only three kinds of relationships. For one-to-one, ask first "is there a reason to keep it separate": no reason means merge, a reason means split. One-to-many is the home turf: the "many" side remembers the identity of the "one" side. Many-to-many always splits into two one-to-many relationships, and the junction entity in the middle gets promoted to a first-class entity the moment it carries attributes, and it can even happen between an entity and itself (self-reference).
- Once the model is set, actions (CRUD, plus batch operations and relationship-derived ones) grow out mechanically. That's what "once the model comes out, most of the problem is solved" means.

From start to finish, we never mentioned a single concrete database. What you're holding is called a **logical data model**, and it only answers "what things exist, what relationships they have, what you can do with them," without caring where the data ultimately lives. The next article (article 03) covers building blocks, and formally answers "which kind of storage should these entities land in"; article 04 covers how to break down requirements, and article 05 folds this modeling approach into a complete problem-solving framework, formally turning the actions this article only gestured at into a real set of APIs.
