# Installing pgSphere 1.1.1

(The following is mostly copied from the LivTel/catalogue-webservices)

1. Download pgSphere [source](https://github.com/mnullmei/pgsphere) and see more details at [here](http://pgsphere.projects.pgfoundry.org/).

2. Install pgSphere:

  `make USE_PGXS=1`

  `sudo make install USE_PGXS=1`

3. If you get an "unknown type name `int4`", then you will need to edit line.h and add the following:

  `typedef int16 int4;`

4. Edit resulting .sql (/usr/share/pgsql/contrib/pg_sphere.sql) file that is used to load the functions.
  * Change instances of LANGUAGE 'C' to LANGUAGE 'c' (i.e. lowercase).
  * Change instances of LANGUAGE 'SQL' to LANGUAGE 'sql' (i.e. lowercase)

5. Load functions into database

  `psql [database name] < /usr/share/pgsql/contrib/pg_sphere.sql`

6. ...... UPGRADING POSTGRESQL ......

Use the pg_upgrade command. This will initially fail due to not having a compatible version of pgSphere. This will need to be recompiled. The above should work, but a more recent method is the following.

7. After adding pgSphere support, add a column coords of property spoint in the database:

  `ALTER TABLE [table name] ADD COLUMN coords SPOINT;`

8. Update coords field with pgSphere spoint type (slow)

  `UPDATE [table name] SET coords = SPOINT(RADIANS(ra), RADIANS(declination));`

9. Add a spherical index on this field (slow)

  `CREATE INDEX [index name] ON [table name] USING GIST(coords);`

10. Sort the table on this index (slow)

  `CLUSTER [index name] ON [table name];`


## Cone search usage

pgSphere takes in arguments in *radians*

`SELECT * FROM [table name] WHERE scircle(spoint(RADIANS(ra), RADIANS(declination)), RADIANS(radius))~coords;`

# Installing Q3C

1. To start the installation, download the [source code](https://github.com/segasai/q3c). The page also contains more use cases.

`make`

`make install`

2. Add the extension to the database

`CREATE EXTENSION q3c;`

4. Create a spatial index with Q3C (slow)

`CREATE INDEX [table name]_q3c_ang2ipix_idx ON [table name] (q3c_ang2ipix(ra, declination));`

5. Sort the table by the index (slow)

`CLUSTER [table name]_q3c_ang2ipix_idx ON [table name];`

6. Analyze your table

`ANALYZE [table name];`


## Cone search usage

Q3C takes in arguments in *degrees*

`SELECT * FROM [table_name] WHERE q3c_radial_query(ra_db, dec_db, ra_search, dec_search, radius);`