Giving customized name to Microservice instances
mvn spring-boot:run -Dspring-boot.run.arguments=--spring.application.instance_id=regionName

If you want to add port as well
mvn spring-boot:run -Dspring-boot.run.arguments=--spring.application.instance_id=regionName,--server.port=8999