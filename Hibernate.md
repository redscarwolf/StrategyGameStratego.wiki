# Notizen für Hibernate

* [config File von Hibernate](https://docs.jboss.org/hibernate/orm/3.3/reference/en-US/html/session-configuration.html)
* [HibernateUtil skript für SessionFactory in Hibernate 4](http://howtodoinjava.com/hibernate/hibarnate-4-how-to-build-sessionfactory/)

+ [Hibernate ORM 5.2.9.Final User Guide](http://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#associations-one-to-many)

* Alter Code um SessionFactory zu erzeugen

 ```Java
 public class HibernateUtil  {
    private static SessionFactory sessionFactory = buildSessionFactory();

    private static SessionFactory buildSessionFactory() {
        try {
            if (sessionFactory == null) {
                Configuration configuration = new Configuration().configure(HibernateUtil.class.getResource("/hibernate.cfg.xml"));
                StandardServiceRegistryBuilder serviceRegistryBuilder = new StandardServiceRegistryBuilder();
                serviceRegistryBuilder.applySettings(configuration.getProperties());
                ServiceRegistry serviceRegistry = serviceRegistryBuilder.build();
                sessionFactory = configuration.buildSessionFactory(serviceRegistry);
            }
            return sessionFactory;
        } catch (Throwable ex) {
            System.err.println("Initial SessionFactory creation failed." + ex);
            throw new ExceptionInInitializerError(ex);
        }
    }

    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
 ```
