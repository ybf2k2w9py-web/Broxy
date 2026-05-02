# Broxy
const http = require("http");  const server = http.createServer((req, res) => {   if (req.url === "/api") {     res.writeHead(200, { "Content-Type": "application/json" });     res.end(JSON.stringify({ msg: "Hello from iSH" }));   } });  server.listen(3000, "0.0.0.0", () => {   console.log("Running on port 3000"); });
