
# Spring boot security using Mysql DB

Add the dependecies to pom.xml:
* mysql
* security
* jdbc starter

creating JPA entity --> user.java which is having username and password
                    --> role.java which having role for the user based on the user can login.

**UserDetailsServiceImpl**
which implemts the interface called _userDetailservice_ -->The interface requires only one read-only method, which simplifies support for new data-access strategies.

 `@Override`
    `public UserDetails loadUserByUsername(String userName) throws UsernameNotFoundException {`
        `Optional<User> optionalUser = usersRepository.findByFirstName(userName);`
        `return Optional.ofNullable(optionalUser).orElseThrow(()->new UsernameNotFoundException("Username Not Found"))`
               `.map(UserDetailsImpl::new).get();`
    `}`

which is searching the user if user is not present throws the usernotfoundexpection or else map to the userdeatilsImple class(create instance of class).

create schema and sql query in the file **schema-mysql.sql** 
