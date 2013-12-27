Mini2Dx provides Maven support through our own Nexus installation. The following guide explains how to set up mini2Dx as a dependency in your project.

**Step 1: Add mini2Dx to your repositories in your pom.xml**

```xml
	<repositories>
		<repository>
			<id>gdx-nightlies</id>
			<url>http://libgdx.badlogicgames.com/nightlies/maven</url>
		</repository>
		<repository>
			<id>mini2Dx-thirdparty</id>
			<name>mini2Dx-thirdparty</name>
			<url>http://mini2dx.org/nexus/content/repositories/thirdparty</url>
		</repository>
		<repository>
			<id>mini2Dx</id>
			<name>mini2Dx</name>
			<url>http://mini2dx.org/nexus/content/repositories/releases</url>
		</repository>
	</repositories>
```

**Step 2: Add mini2Dx as a dependency in your pom.xml**
```xml
		<dependencies>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-core</artifactId>
				<version>0.9.1</version>
			</dependency>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-tiled</artifactId>
				<version>0.9.1</version>
			</dependency>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-dependency-injection</artifactId>
				<version>0.9.1</version>
			</dependency>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-ecs</artifactId>
				<version>0.9.1</version>
			</dependency>
		</dependencies>
```

In your desktop project, add the desktop-specific mini2Dx dependencies.
```xml
		<dependencies>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-dependency-injection-desktop</artifactId>
				<version>0.9.1</version>
			</dependency>
		</dependencies>
```

In your Android project, add the Android-specific mini2Dx dependencies.
```xml
		<dependencies>
			<dependency>
				<groupId>org.mini2Dx</groupId>
				<artifactId>mini2Dx-dependency-injection-android</artifactId>
				<version>0.9.1</version>
			</dependency>
		</dependencies>
```