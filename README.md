# Digital-wallet-application
// WalletCard.jsx
// Reusable component - receives wallet data and handlers via props
import React from "react";
import styles from "./WalletCard.module.css";

function WalletCard({ wallet, onAddMoney, onSendMoney }) {
  return (
    <div className={styles.walletCard}>
      <h3>{wallet.ownerName}</h3>
      <p className={styles.walletId}>Wallet ID: {wallet.id}</p>
      <h2 className={styles.balance}>
        {wallet.currency} {wallet.balance.toFixed(2)}
      </h2>
      <p className={styles.status}>
        {wallet.active ? "Active Wallet" : "Frozen"}
      </p>
      <div className={styles.actions}>
        <button className="btn btn-primary" onClick={onAddMoney}>
          Add Money
        </button>
        <button
          className="btn btn-success"
          disabled={!wallet.active || wallet.balance <= 0}
          onClick={onSendMoney}
        >
          Send Money
        </button>
      </div>
    </div>
  );
}

export default WalletCard;
// SendMoney.jsx - Controlled form with validation & Axios API
import React, { useState, useEffect } from "react";
import { getWalletBalance, sendMoney } from "../services/api";

function SendMoney({ walletId }) {
  const [balance, setBalance] = useState(0);
  const [recipient, setRecipient] = useState("");
  const [amount, setAmount] = useState("");
  const [note, setNote] = useState("");
  const [status, setStatus] = useState("");

  useEffect(() => {
    getWalletBalance(walletId).then((data) => setBalance(data.balance));
  }, [walletId]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    const numericAmount = parseFloat(amount);
    if (!recipient.trim() || isNaN(numericAmount) || numericAmount <= 0) {
      setStatus("Please enter a valid recipient ID and amount.");
      return;
    }
    if (numericAmount > balance) {
      setStatus("Insufficient balance for this transfer.");
      return;
    }
    try {
      const res = await sendMoney({
        fromWalletId: walletId, toWalletId: recipient.trim(),
        amount: numericAmount, note: note.trim(),
      });
      setBalance(res.updatedBalance);
      setRecipient(""); setAmount(""); setNote("");
      setStatus(`Transfer successful! Txn ID: ${res.transactionId}`);
    } catch (err) {
      setStatus("Transfer failed. Please verify recipient and try again.");
    }
  };

  return (
    <form onSubmit={handleSubmit} className="send-money-form">
      <p><strong>Available Balance:</strong> ₹{balance.toFixed(2)}</p>
      <input type="text" className="form-control mb-2"
        placeholder="Recipient Wallet ID / UPI ID"
        value={recipient} onChange={(e) => setRecipient(e.target.value)} />
      <input type="number" className="form-control mb-2"
        placeholder="Amount (INR)"
        value={amount} onChange={(e) => setAmount(e.target.value)} />
      <input type="text" className="form-control mb-2"
        placeholder="Remarks (optional)"
        value={note} onChange={(e) => setNote(e.target.value)} />
      <button type="submit" className="btn btn-success">Send Money</button>
      {status && <p className="status-message mt-2">{status}</p>}
    </form>
  );
}
export default SendMoney;
// App.jsx - React Router setup for client-side navigation
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Home from "./pages/Home";
import Dashboard from "./pages/Dashboard";
import AddMoneyPage from "./pages/AddMoneyPage";
import SendMoneyPage from "./pages/SendMoneyPage";
import TransactionsPage from "./pages/TransactionsPage";

function App() {
  return (
    <BrowserRouter>
      <Navbar />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/add-money" element={<AddMoneyPage />} />
        <Route path="/send-money" element={<SendMoneyPage />} />
        <Route path="/transactions" element={<TransactionsPage />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
// services/api.js - Centralized Axios client for backend REST API
import axios from "axios";

const API = axios.create({
  baseURL: "http://localhost:5000/api",
});

export const getWalletBalance = async (walletId) => {
  const res = await API.get(`/wallets/${walletId}`);
  return res.data;
};

export const addMoney = async (payload) => {
  const res = await API.post("/wallets/add-funds", payload);
  return res.data;
};
export const sendMoney = async (payload) => {
  const res = await API.post("/transactions/transfer", payload);
  return res.data;
};
export const getTransactions = async (walletId) => {
  const res = await API.get(`/transactions/${walletId}`);
  return res.data;
};
