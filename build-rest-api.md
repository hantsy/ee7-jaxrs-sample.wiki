#Create RESTful APIs

In Java EE 7, Jaxrs is the standard specification for building RESTful API. In Jaxrs 2.0, a new Client API was introduced which it is easy to consume RESTful API, also provided an approach to test RESTful API.

What is REST? Please read [the dessertion from doctor Roy Thomas Fielding](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm).

## Overview of API design

There are much debate between **Contrat First** or **Code First** when you design APIs. I do not want to express which is right. But use either of these approaches, you have to have a hight level plan for your APIs, even in your mind.

For the operations of a blog system, which could provide APIs for:

1. create new post.
2. update existing post.
3. query posts by inputing keyword.

According to the convention of REST and HTTP protocol specification, the post APIs can be designed as the following table.

|Uri|Http Method|Request|Response|Description|
|---|---|---|---|---|
|/posts|GET||200, [{'id':1, 'title'},{}]|Get all posts|
|/posts|POST|{'title':'test title','content':'test content'}|201|Create a new post|
|/posts/{id}|GET||200, {'id':1, 'title'}|Get a post by id|
|/posts/{id}|PUT|{'title':'test title','content':'test content'}|204|Update a post|
|/posts/{id}|DELETE||204|Delete a post|

Then I will code on it directly, and make the API desgin become true.

##Create domain objects

I do not make things complex, in this sample, only one domain object will be created. It is the `Post` entity. In the DDD concept, entity is a persistent object with an identity. In Java EE world, JPA entity satify the requirement.


	@Entity
	@Table(name = "posts")
	@Data
	@Builder
	@NoArgsConstructor
	@AllArgsConstructor
	public class Post implements Serializable {

		/**
		 * 
		 */
		private static final long serialVersionUID = 1L;

		@Id
		@GeneratedValue(strategy = GenerationType.AUTO)
		@Column(name="id")
		private Long id;
		
		@Version
		@Column(name="version")
		private Long version;
		
		@Column(name="title")
		@NotBlank
		private String title;
		
		@Column(name="content")
		@NotBlank
		private String content;

	}

If you have used JPA before, all of these fields in `Post` are easy to understand, beside `Data`, `Builder`, `NoArgsConstructor`, and `AllArgsConstructor` annotatotions. They are from [Lombok project](http://lombokproject.org), which will generate extra codes for the hosted class via Java complier annotation processor(a feature introduced in Java 5 in 2004) when compile the codes. 

`Data` will generate getters, setters, equals and hashCode, toString for `Post`. `Builder` will generate a `Builder` class in the 
`Post` to build Post object in fluent API. `NoArgsConstructor` will generate a none argument constructor for `Post`, `AllArgsConstructor` will generate a constructor includs all fields of `Post` as arguments. 

Include lombok in the project classpath, edit the *pom.xml* and add dependency.

	<dependency>
		<groupId>org.projectlombok</groupId>
		<artifactId>lombok</artifactId>
		<version>1.16.8</version>
	</dependency>

**NOTE**: If you are using NetBeans IDE, till now the lombok is supported seamless. For the users of JBoss Developer Studio(and other Eclipse based IDEs) and Intellij IDEA, there are extra steps required, please see [Lombok project](http://lombokproject.org) to add Lombok support to your IDEs.

Write a simple JUnit test for the `Post` and make sure the generated codes are working.

	public class PostTest {

		private static final String TITLE = "test_title";
		private static final String CONTENT = "test_content";

		@BeforeClass
		public static void beforeClass() {
		}

		@AfterClass
		public static void afterClass() {
		}

		@Before
		public void setup() {
		}

		@After
		public void teardown() {
		}

		@Test
		public void testPost() {
			Post post = Fixtures.newPost(TITLE, CONTENT);
			assertNull(post.getId());
			assertEquals(TITLE, post.getTitle());
			assertEquals(CONTENT, post.getContent());
		}

	}

In the `assertEquals` statement, `getTitle` and `getContent` are used, which are not existed in the `Post` source code, but via Lombok's assistance, they are available in the compiled `Post` class. It is magic. 

##Create repository

Create a repository for Post, named `PostRepository` and use the a RDBMS database for the repository storage and provide features described in the first section:

1. retrieve data from database.
2. save Post entity into database.
3. update Post in database.
4. delete post from database.

The following is the content of `PostRepository`.

	@Stateless
	public class PostRepository {

		@PersistenceContext
		private EntityManager em;

		public List<Post> findByKeyword(String keyword) {
			CriteriaBuilder cb = this.em.getCriteriaBuilder();

			CriteriaQuery<Post> q = cb.createQuery(Post.class);
			Root<Post> c = q.from(Post.class);

			List<Predicate> predicates = new ArrayList<>();

			if (StringUtils.isNotBlank(keyword)) {
				predicates.add(
					cb.or(
						cb.like(c.get(Post_.title), '%' + keyword + '%'),
						cb.like(c.get(Post_.content), '%' + keyword + '%')
					)
				);
			}

			q.where(predicates.toArray(new Predicate[predicates.size()]));

			TypedQuery<Post> query = em.createQuery(q);

			return query.getResultList();
		}
		
		public Post findById(Long id) {
			return em.find(Post.class, id);
		}

		public Post save(Post entity) {
			if (entity.getId() == null) {
				em.persist(entity);

				return entity;
			} else {
				return em.merge(entity);
			}
		}
		
		public void delete(Post entity) {
			Post _post = em.merge(entity);
			em.remove(_post);
		}

	}

The code is simple and stupid. A`@Stateless` annotated on the `PostRepository` is to get JTA transaction support automaticially. You maybe notice there is a `Post_`  used in the `findByKeyword` method, which is the JPA entity metadata and use for typesafe criteria query, it is a feature introduced in JPA 2.0. In this project it is generated by Hibernate metadata generator. Open `pom.xml`, search **hibernate-jpamodelgen** and you can find it.

	<dependency>
		<groupId>org.hibernate</groupId>
		<artifactId>hibernate-jpamodelgen</artifactId>
		<scope>provided</scope>
	</dependency>

Be careful about the annotation processing, Lombok modifies the targer class directly, and Hibernate JPA metadata generator generates new class `Post_` in the  **target/generated-sources/annotations** folder. 

Configure maven compiler plugin to specify the annotation processors will be used.

	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-compiler-plugin</artifactId>
		<version>3.5.1</version>
		<configuration>
			<compilerArgument>-Xlint</compilerArgument>
			<annotationProcessors>
				<annotationProcessor>lombok.launch.AnnotationProcessorHider$AnnotationProcessor</annotationProcessor>
				<annotationProcessor>org.hibernate.jpamodelgen.JPAMetaModelEntityProcessor</annotationProcessor>
			</annotationProcessors>
		</configuration>
	</plugin>



**NOTE**: NetBeans users do not need any extra steps for annotation processor support. Unfortunately, there will be some errors displayed in Eclipse based IDEs. 

If you are using JBoss Developer Studio, open project perference, select **Java compiler**/**Annotation processing**, enable Java annotation processor and choose the location of generated sources.

![compiler annotation processing locations](https://github.com/hantsy/angularjs-ee7-sample/wiki/compiler-apt.png)

And find **Maven**/**Annotation processing**, enable annotation processing support for Maven.

![maven annotation processing locations](https://github.com/hantsy/angularjs-ee7-sample/wiki/mvn-apt.png)

 