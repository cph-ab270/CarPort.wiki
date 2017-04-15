# Selecting
To select something from the database you have 2 options:

either you use a static finder field of the entity class you're selecting or generated query class of the specif entity (QUser, QMaterial,..).

To select carport with id 1 you would then use:

`Carport carport = Carport.find.byId(1);`
or
`Carport carport = new QCarport().id.equalTo(carportId).findUnique();`

you can also apply more complicated queries, like this: 

`Carport carport = new QCarport().id.between(1,5).defaultLength.greaterThan(10).findUnique();`

Which is the same as
`SELECT * FROM carport WHERE id BETWEEN 1 AND 5 AND default_length > 10`

You can also order stuff, all you can think off basically.

# Inserting

To insert something you create a desired Entity object, fill it with data using setters, or you can optionally add a constructor (you can do that to any entity in cba.org.domain) like this:

`User user = new User("name");`
`Ebean.save(user);`

Considering that there's a matching constructor defined in User class and that name is enough data to successfully insert into the database.

# Relationships between entities

When you want to join tables together, it depends on the [mapping](http://ebean-orm.github.io/docs/mapping/) of the entities, which is essentially a 1 to 1 code representation of relationships between tables in the database.

Let's take a look at [Carport](https://github.com/Ejdems666/CarPort/blob/master/src/main/java/org/cba/domain/Carport.java) and [DefaultMaterial](https://github.com/Ejdems666/CarPort/blob/master/src/main/java/org/cba/domain/DefaultMaterial.java) (list of materials) entities.

In DefaultMaterial we have a ManyToOne reference to Carport entity (just like with foreign keys in the database):

` @ManyToOne
    private Carport carport;`

In Carport we have OneToMany reference to list of DefaultMaterials:

`
@OneToMany(mappedBy = "carport")
private List<DefaultMaterial> defaultMaterials;
`

Therefore to get a list of defaultMaterials by Carport with id = 1 we do this:

`Carport carport = Carport.find.byId(1);
carport.getDefaultMaterials();`

Considering there is a setter for defaultMaterials in Carport class.

Notice that when we use a OneToMany mapping we need to specify name of the class parameter on the other side of the relation. in this case Carport in DefaultMaterial is referenced by DefaultMaterial.carport therefore we need to specify it on the other side in the Carport entity (int the "mappedBy" parameter):

``
@OneToMany(mappedBy = "carport")
private List<DefaultMaterial> defaultMaterials;
``