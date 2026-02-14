import tkinter as tk
from tkinter import messagebox, simpledialog
from theory.scales import gerar_escala_maior, gerar_escala_menor
from theory.harmony import gerar_progressao
from theory.intervals import gerar_intervalo_gui

# ===== CORES =====
BG_COLOR = "#1e1e2f"
BTN_COLOR = "#4e73df"
TEXT_COLOR = "#ffffff"
INPUT_COLOR = "#2c2f48"

def escala_maior():
    tonica = entrada.get().upper()
    try:
        resultado.set(" ".join(gerar_escala_maior(tonica)))
    except:
        messagebox.showerror("Erro", "Tom inválido!")

def escala_menor():
    tonica = entrada.get().upper()
    try:
        resultado.set(" ".join(gerar_escala_menor(tonica)))
    except:
        messagebox.showerror("Erro", "Tom inválido!")

def progressao():
    tonica = entrada.get().upper()
    prog = gerar_progressao(tonica)
    if isinstance(prog, list):
        resultado.set(" - ".join(prog))
    else:
        resultado.set(prog)

def intervalo():
    pergunta, resposta = gerar_intervalo_gui()
    user = simpledialog.askstring("Intervalo", pergunta)
    if user and user.lower() == resposta.lower():
        messagebox.showinfo("Resultado", "✔️ Correto!")
    else:
        messagebox.showinfo("Resultado", f"❌ Resposta: {resposta}")

# ===== JANELA =====
root = tk.Tk()
root.title("Music Theory Tool")
root.geometry("450x500")
root.configure(bg=BG_COLOR)
root.resizable(False, False)

# ===== TÍTULO =====
titulo = tk.Label(
    root,
    text="🎵 Music Theory Tool",
    font=("Segoe UI", 20, "bold"),
    bg=BG_COLOR,
    fg=TEXT_COLOR
)
titulo.pack(pady=20)

# ===== INPUT =====
entrada = tk.Entry(
    root,
    font=("Segoe UI", 14),
    bg=INPUT_COLOR,
    fg=TEXT_COLOR,
    insertbackground=TEXT_COLOR,
    justify="center",
    relief="flat"
)
entrada.pack(pady=10, ipadx=10, ipady=8)

# ===== RESULTADO =====
resultado = tk.StringVar()

saida = tk.Label(
    root,
    textvariable=resultado,
    font=("Segoe UI", 14),
    bg=BG_COLOR,
    fg="#00ffcc",
    wraplength=400
)
saida.pack(pady=20)

# ===== BOTÕES =====
frame_botoes = tk.Frame(root, bg=BG_COLOR)
frame_botoes.pack(pady=10)

def criar_botao(texto, comando):
    return tk.Button(
        frame_botoes,
        text=texto,
        command=comando,
        font=("Segoe UI", 12),
        bg=BTN_COLOR,
        fg="white",
        activebackground="#2e59d9",
        activeforeground="white",
        relief="flat",
        width=25,
        height=2,
        cursor="hand2"
    )

criar_botao("Escala Maior", escala_maior).pack(pady=5)
criar_botao("Escala Menor", escala_menor).pack(pady=5)
criar_botao("Progressão Harmônica", progressao).pack(pady=5)
criar_botao("Treinar Intervalo", intervalo).pack(pady=5)

# ===== RODAR APP =====
root.mainloop()
