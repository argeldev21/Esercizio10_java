Codice SQL per creare le tabelle e impostare le relazioni con chiavi esterne:

CREATE TABLE dipendenti (
    id_dipendente INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    cognome VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    stipendio DECIMAL(10,2) NOT NULL CHECK (stipendio >= 0),
    data_assunzione DATE NOT NULL
);
CREATE TABLE reparti (
    id_reparto INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    responsabile_id INT,
    FOREIGN KEY (responsabile_id) REFERENCES dipendenti(id_dipendente)
);
CREATE TABLE progetti (
    id_progetto INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    data_inizio DATE NOT NULL
);
CREATE TABLE assegnazioni_progetti (
    id_assegnazione INT PRIMARY KEY AUTO_INCREMENT,
    dipendente_id INT NOT NULL,
    progetto_id INT NOT NULL,
    FOREIGN KEY (dipendente_id) REFERENCES dipendenti(id_dipendente),
    FOREIGN KEY (progetto_id) REFERENCES progetti(id_progetto),
    UNIQUE (dipendente_id, progetto_id)
);
