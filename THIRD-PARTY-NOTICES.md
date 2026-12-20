# Third-party notices

The `LICENSE` file covers FAO's code. This repository also contains files written by others, listed here, which keep their own
licences. The licence shown is the one stated in the file itself, unless noted. This list was made from the file headers on
2026-12-20. It is information, not legal advice. Libraries that Maven downloads during the build are not listed.

| Files | Component | Copyright | Licence |
|---|---|---|---|
| `test-common/src/main/java/org/sola/services/common/test/UnZip.java` | UnZip | 1996-2002 Ian F. Darwin | BSD 2-clause |
| `test-common/src/main/resources/glassfish/domains/domain1/config/admin-keyfile`<br>`test-common/src/main/resources/glassfish/domains/domain1/config/domain.xml`<br>`test-common/src/main/resources/glassfish/domains/domain1/config/login.conf`<br>`test-common/src/main/resources/glassfish/domains/domain1/config/server.policy` | GlassFish server configuration | 2004-2011 Oracle and/or its affiliates (years vary by file) | CDDL or GPL 2 |
| `test-common/src/main/resources/glassfish/__cp_jdbc_ra.rar`<br>`test-common/src/main/resources/glassfish/__dm_jdbc_ra.rar`<br>`test-common/src/main/resources/glassfish/__xa_jdbc_ra.rar`<br>`test-common/src/main/resources/glassfish/lib/install/applications` | GlassFish JDBC connectors | Not stated in the files | Not stated in the files; part of GlassFish |
| `test-common/src/main/resources/glassfish/lib/postgresql-9.0-801.jdbc4.jar` | PostgreSQL JDBC driver 9.0-801 | Not stated in the file | Not stated in the file; the PostgreSQL project publishes it under a BSD licence |

All of these are used only by the automated tests.
