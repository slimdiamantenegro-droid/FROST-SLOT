const express = require("express");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

let users = [];

// Cadastro
app.post("/register", (req, res) => {
  const { username, password } = req.body;

  const user = {
    username,
    password,
    balance: 0,
    freeSpins: 10,
    hasDeposited: false
  };

  users.push(user);
  res.json({ message: "Usuário criado!", user });
});

// Login
app.post("/login", (req, res) => {
  const { username, password } = req.body;

  const user = users.find(u => u.username === username && u.password === password);

  if (!user) return res.status(401).json({ error: "Login inválido" });

  res.json(user);
});

// Depositar (simulado)
app.post("/deposit", (req, res) => {
  const { username, amount } = req.body;

  const user = users.find(u => u.username === username);

  if (!user) return res.status(404).json({ error: "Usuário não encontrado" });

  if (amount < 5) return res.status(400).json({ error: "Depósito mínimo R$5" });

  user.balance += amount;
  user.hasDeposited = true;

  res.json({ message: "Depósito realizado", balance: user.balance });
});

// Sacar
app.post("/withdraw", (req, res) => {
  const { username, amount } = req.body;

  const user = users.find(u => u.username === username);

  if (!user.hasDeposited) {
    return res.status(400).json({ error: "Deposite antes de sacar" });
  }

  if (user.balance < amount) {
    return res.status(400).json({ error: "Saldo insuficiente" });
  }

  user.balance -= amount;

  res.json({ message: "Saque realizado", balance: user.balance });
});

// Jogar slot (simples)
app.post("/spin", (req, res) => {
  const { username } = req.body;
  const user = users.find(u => u.username === username);

  if (!user) return res.status(404).json({ error: "Usuário não encontrado" });

  if (user.freeSpins > 0) {
    user.freeSpins--;
  } else if (user.balance < 1) {
    return res.status(400).json({ error: "Saldo insuficiente" });
  } else {
    user.balance -= 1;
  }

  const win = Math.random() < 0.3;
  if (win) user.balance += 5;

  res.json({
    win,
    balance: user.balance,
    freeSpins: user.freeSpins
  });
});

app.listen(3000, () => console.log("Servidor rodando na porta 3000"));
