FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    x11-apps \ 
    xauth \
    default-jre \
    && rm -rf /var/lib/apt/lists/*


WORKDIR /app

COPY calc.jar /app/calc.jar

ENV DISPLAY=host.docker.internal:0.0

CMD ["java", "-jar", "calc.jar"]