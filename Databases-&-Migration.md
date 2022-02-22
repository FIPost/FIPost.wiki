Voor de services van Ipost zijn er 2 soorten databases, de azure cloud sql database en de lokale docker database.

Het is van belang tijdens het testen niet met de cloud database te werken dus probeer dat niet te veranderen.

In de appsettings.Development moet de connection string naar de juiste server. deze wordt in Docker gemaakt via de docker-compose file. Een voorbeeld hiervan komt hieronder.

version: "3.7" services: pkg: build: context: . dockerfile: Dockerfile.local container_name: pakketservice ports: - "0.0.0.0:5001:5001" depends_on: - pakket_db networks: - ipost-network pakket_db: image: "mcr.microsoft.com/mssql/server" volumes: - pakket_volume:/var/opt/mssql

    environment:
        SA_PASSWORD: "Your_password123"
        ACCEPT_EULA: "Y"
    ports:
        - "1433"
        - "1001:1433"
    networks: 
      - ipost-network
volumes: pakket_volume:

networks: ipost-network: external: true