# Sii - Interview Setup

This project is configured as a simple Maven Java app for technical interviews.

## Prerequisites

- Java JDK `8+` (project currently builds with Java 17)
- Git
- Maven `3.6+`

## Verify Installed Tools

```bash
java -version
javac -version
git --version
mvn -version
```

## Install Missing Tools (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y git maven openjdk-17-jdk
```

If you prefer Gradle instead of Maven:

```bash
sudo apt install -y gradle
```

## Build and Run

```bash
mvn clean package
java -cp target/classes org.example.Main
```

Or run directly with JDK:

```bash
javac -d out src/main/java/org/example/Main.java
java -cp out org.example.Main
```

