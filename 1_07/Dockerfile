FROM  ubuntu:24.04

WORKDIR /usr/src/app

COPY ./script.sh .

RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
RUN chmod +x script.sh

CMD ["./script.sh"]