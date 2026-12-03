# Zeoza website (React + Spring Boot)
## Run locally
1. Terminal 1: `cd backend && mvn spring-boot:run`
2. Terminal 2: `cd frontend && npm install && npm run dev` -> http://localhost:5173
## Build for production (single JAR)
1. `cd frontend && npm install && npm run build` (outputs into backend/src/main/resources/static)
2. `cd ../backend && mvn clean package`
3. Upload `target/zeoza-1.0.jar` to your server and run: `java -jar zeoza-1.0.jar`
## Host on your .in domain
- Get a VPS (AWS Lightsail, DigitalOcean, Hostinger VPS) with Java 17.
- In your domain DNS, add an A record for @ and www pointing to the server IP.
- Install Nginx as reverse proxy to localhost:8080, then run `sudo certbot --nginx -d yourdomain.in -d www.yourdomain.in` for free HTTPS.
- Run the JAR as a systemd service so it restarts automatically.
## Bank logos
Put official logo files (SVG/PNG-as-.svg) in `frontend/public/banks/` named: sbi, hdfc, icici, axis, kotak, pnb, bob, canara, union, idfc, indusind, yes, bajaj, tata, muthoot, federal (e.g. `sbi.svg`). They appear automatically; until then a coloured badge shows.
# Zeoza4
