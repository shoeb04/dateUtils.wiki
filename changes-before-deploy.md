C:\Tools\apache-maven-3.6.3\conf
in mvn settings.xml

<server>
      <id>releases</id>
      <username>kmayer10</username>
      <password>b414a01ea9a08d61ee88cae0dc4314232c2b90f7</password>
    </server>

in POM
C:\Users\Administrator\dateUtils
<distributionManagement>
		<repository>
				<id>releases</id>
				<name>Internal Releases</name>
				<url>https://maven.pkg.github.com/kmayer10/dateUtils</url>
			</repository>
		<!--<snapshotRepository>
			<id>snapshots</id>
			<name>Internal Snapshots</name>
			<url>https://maven.pkg.github.com/OWNER/REPOSITORY</url>
		</snapshotRepository>-->
</distributionManagement>

--------------------
in pom
<repository>
				<id>releases</id>
				<name>Internal Releases</name>
				<url>https://maven.pkg.github.com/shoeb04/dateUtils</url>
			</repository>
---------------
  <version>1.0</version>