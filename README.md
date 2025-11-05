(() => {
  const rows = Array.from(document.querySelectorAll("table tr"));
  const addresses = rows
    .map(r => {
      const cell = r.querySelector("td");
      return cell ? cell.innerText.trim() : null;
    })
    .filter(v => v && v.startsWith("0x"));
  const unique = [...new Set(addresses)];
  const blob = new Blob([unique.join("\n")], { type: "text/plain" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "wallets.txt";
  a.click();
})();
