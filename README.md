* Sistema de aluguel de jogos simples mais funcional onde você escolhe a forma de pagamento em que deseja efetuar a compra e visualiza seu histórico de compras.

import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3
from datetime import datetime, timedelta
import json

# ========== BANCO DE DADOS ==========
class DatabaseManager:
    def __init__(self):
        self.conn = sqlite3.connect('jogos_aluguel.db')
        self.cursor = self.conn.cursor()
        self.criar_tabelas()
    
    def criar_tabelas(self):
        # Tabela de Jogos
        self.cursor.execute('''CREATE TABLE IF NOT EXISTS jogos (
            id INTEGER PRIMARY KEY,
            nome TEXT NOT NULL,
            preco_diario REAL,
            versao TEXT,
            instalado INTEGER DEFAULT 0
        )''')
        
        # Tabela de Aluguéis
        self.cursor.execute('''CREATE TABLE IF NOT EXISTS alugueis (
            id INTEGER PRIMARY KEY,
            jogo_id INTEGER,
            data_aluguel TEXT,
            data_devolucao TEXT,
            metodo_pagamento TEXT,
            status TEXT DEFAULT 'ativo',
            FOREIGN KEY(jogo_id) REFERENCES jogos(id)
        )''')
        
        # Tabela de Pagamentos
        self.cursor.execute('''CREATE TABLE IF NOT EXISTS pagamentos (
            id INTEGER PRIMARY KEY,
            aluguel_id INTEGER,
            metodo TEXT,
            valor REAL,
            data TEXT,
            FOREIGN KEY(aluguel_id) REFERENCES alugueis(id)
        )''')
        
        self.conn.commit()
        self.inserir_jogos_padrao()
    
    def inserir_jogos_padrao(self):
        jogos = [
            ('Elden Ring', 15.00, '1.0'),
            ('Cyberpunk 2077', 12.00, '2.0'),
            ('Starfield', 18.00, '1.1'),
            ('Baldur\'s Gate 3', 14.00, '1.2'),
            ('The Legend of Zelda', 16.00, '1.0'),
        ]
        
        self.cursor.execute('SELECT COUNT(*) FROM jogos')
        if self.cursor.fetchone()[0] == 0:
            self.cursor.executemany('INSERT INTO jogos (nome, preco_diario, versao) VALUES (?, ?, ?)', jogos)
            self.conn.commit()
    
    def obter_jogos(self):
        self.cursor.execute('SELECT * FROM jogos')
        return self.cursor.fetchall()
    
    def alugar_jogo(self, jogo_id, dias, metodo_pagamento):
        data_aluguel = datetime.now().strftime('%Y-%m-%d')
        data_devolucao = (datetime.now() + timedelta(days=dias)).strftime('%Y-%m-%d')
        
        self.cursor.execute('SELECT preco_diario FROM jogos WHERE id = ?', (jogo_id,))
        preco = self.cursor.fetchone()[0]
        valor_total = preco * dias
        
        self.cursor.execute('''INSERT INTO alugueis (jogo_id, data_aluguel, data_devolucao, metodo_pagamento)
                            VALUES (?, ?, ?, ?)''',
                          (jogo_id, data_aluguel, data_devolucao, metodo_pagamento))
        
        aluguel_id = self.cursor.lastrowid
        self.cursor.execute('''INSERT INTO pagamentos (aluguel_id, metodo, valor, data)
                            VALUES (?, ?, ?, ?)''',
                          (aluguel_id, metodo_pagamento, valor_total, data_aluguel))
        
        self.conn.commit()
        return valor_total
    
    def instalar_jogo(self, jogo_id):
        self.cursor.execute('UPDATE jogos SET instalado = 1 WHERE id = ?', (jogo_id,))
        self.conn.commit()
    
    def atualizar_jogo(self, jogo_id, nova_versao):
        self.cursor.execute('UPDATE jogos SET versao = ? WHERE id = ?', (nova_versao, jogo_id))
        self.conn.commit()

# ========== INTERFACE GRÁFICA ==========
class AplicacaoAluguelJogos:
    def __init__(self, root):
        self.root = root
        self.root.title('Aluguel de Jogos - GameRent')
        self.root.geometry('800x600')
        self.db = DatabaseManager()
        
        self.criar_interface()
    
    def criar_interface(self):
        # Abas
        self.notebook = ttk.Notebook(self.root)
        self.notebook.pack(fill='both', expand=True, padx=10, pady=10)
        
        # Aba 1: Listar Jogos
        self.aba_jogos = ttk.Frame(self.notebook)
        self.notebook.add(self.aba_jogos, text='Catálogo de Jogos')
        self.criar_aba_jogos()
        
        # Aba 2: Alugar Jogo
        self.aba_aluguel = ttk.Frame(self.notebook)
        self.notebook.add(self.aba_aluguel, text='Alugar Jogo')
        self.criar_aba_aluguel()
        
        # Aba 3: Instalar/Atualizar
        self.aba_gerenciar = ttk.Frame(self.notebook)
        self.notebook.add(self.aba_gerenciar, text='Gerenciar Jogos')
        self.criar_aba_gerenciar()
    
    def criar_aba_jogos(self):
        ttk.Label(self.aba_jogos, text='Jogos Disponíveis', font=('Arial', 12, 'bold')).pack(pady=10)
        
        # Treeview
        colunas = ('ID', 'Nome', 'Preço/Dia', 'Versão', 'Instalado')
        self.tree = ttk.Treeview(self.aba_jogos, columns=colunas, height=15)
        self.tree.column('#0', width=0, stretch=tk.NO)
        self.tree.column('ID', width=30)
        self.tree.column('Nome', width=200)
        self.tree.column('Preço/Dia', width=100)
        self.tree.column('Versão', width=80)
        self.tree.column('Instalado', width=80)
        
        for col in colunas:
            self.tree.heading(col, text=col)
        
        self.tree.pack(fill='both', expand=True, padx=10, pady=10)
        self.atualizar_lista_jogos()
    
    def atualizar_lista_jogos(self):
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        for jogo in self.db.obter_jogos():
            status = 'Sim' if jogo[4] else 'Não'
            self.tree.insert('', 'end', values=(jogo[0], jogo[1], f'R$ {jogo[2]:.2f}', jogo[3], status))
    
    def criar_aba_aluguel(self):
        frame_form = ttk.LabelFrame(self.aba_aluguel, text='Formulário de Aluguel', padding=10)
        frame_form.pack(fill='both', expand=True, padx=10, pady=10)
        
        ttk.Label(frame_form, text='Selecione um Jogo:').grid(row=0, column=0, sticky='w', pady=5)
        self.combo_jogos = ttk.Combobox(frame_form, values=[j[1] for j in self.db.obter_jogos()], state='readonly')
        self.combo_jogos.grid(row=0, column=1, padx=5)
        
        ttk.Label(frame_form, text='Dias de Aluguel:').grid(row=1, column=0, sticky='w', pady=5)
        self.spin_dias = ttk.Spinbox(frame_form, from_=1, to=30)
        self.spin_dias.grid(row=1, column=1, padx=5)
        
        ttk.Label(frame_form, text='Forma de Pagamento:').grid(row=2, column=0, sticky='w', pady=5)
        self.combo_pagamento = ttk.Combobox(frame_form, values=['Cartão', 'Pix', 'Boleto'], state='readonly')
        self.combo_pagamento.grid(row=2, column=1, padx=5)
        
        ttk.Button(frame_form, text='Alugar Jogo', command=self.alugar_jogo).grid(row=3, column=0, columnspan=2, pady=20)
    
    def alugar_jogo(self):
        if not self.combo_jogos.get() or not self.spin_dias.get() or not self.combo_pagamento.get():
            messagebox.showerror('Erro', 'Preencha todos os campos!')
            return
        
        jogo_id = [j[0] for j in self.db.obter_jogos() if j[1] == self.combo_jogos.get()][0]
        dias = int(self.spin_dias.get())
        metodo = self.combo_pagamento.get()
        
        valor = self.db.alugar_jogo(jogo_id, dias, metodo)
        messagebox.showinfo('Sucesso', f'Jogo alugado! Valor: R$ {valor:.2f}')
    
    def criar_aba_gerenciar(self):
        frame_ops = ttk.LabelFrame(self.aba_gerenciar, text='Gerenciar Jogos', padding=10)
        frame_ops.pack(fill='both', expand=True, padx=10, pady=10)
        
        ttk.Label(frame_ops, text='Selecione um Jogo:').pack(pady=5)
        self.combo_gerenciar = ttk.Combobox(frame_ops, values=[j[1] for j in self.db.obter_jogos()], state='readonly')
        self.combo_gerenciar.pack(pady=5)
        
        ttk.Button(frame_ops, text='Instalar Jogo', command=self.instalar_jogo).pack(pady=10)
        
        ttk.Label(frame_ops, text='Nova Versão:').pack(pady=5)
        self.entry_versao = ttk.Entry(frame_ops)
        self.entry_versao.pack(pady=5)
        
        ttk.Button(frame_ops, text='Atualizar Jogo', command=self.atualizar_jogo).pack(pady=10)
    
    def instalar_jogo(self):
        if not self.combo_gerenciar.get():
            messagebox.showerror('Erro', 'Selecione um jogo!')
            return
        
        jogo_id = [j[0] for j in self.db.obter_jogos() if j[1] == self.combo_gerenciar.get()][0]
        self.db.instalar_jogo(jogo_id)
        self.atualizar_lista_jogos()
        messagebox.showinfo('Sucesso', 'Jogo instalado!')
    
    def atualizar_jogo(self):
        if not self.combo_gerenciar.get() or not self.entry_versao.get():
            messagebox.showerror('Erro', 'Preencha os campos!')
            return
        
        jogo_id = [j[0] for j in self.db.obter_jogos() if j[1] == self.combo_gerenciar.get()][0]
        self.db.atualizar_jogo(jogo_id, self.entry_versao.get())
        self.atualizar_lista_jogos()
        messagebox.showinfo('Sucesso', 'Jogo atualizado!')

# ========== EXECUTAR APLICAÇÃO ==========
if __name__ == '__main__':
    root = tk.Tk()
    app = AplicacaoAluguelJogos(root)
    root.mainloop()# aluguel-de-jogos-2.0-

