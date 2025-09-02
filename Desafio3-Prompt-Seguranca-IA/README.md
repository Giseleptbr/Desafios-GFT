# Desafio 3 – Perguntando para a IA com segurança

## Prompt (C#)
Estou desenvolvendo um sistema em C# para cadastro de usuários. 
Atualmente tenho um método que salva diretamente o e-mail e a senha no banco:

public bool RegisterUser(string email, string password)
{
    // TODO: salvar no banco
    return true;
}

Sei que salvar a senha em texto puro não é seguro. 
Gostaria que você me explicasse quais são as melhores práticas para armazenar senhas em C#, 
incluindo o uso de hashing seguro (por exemplo, bcrypt, PBKDF2 ou Argon2),
como gerar e armazenar o salt, e um exemplo simples de implementação usando bibliotecas recomendadas no .NET. 

Também explique por que não é recomendável usar funções de hash simples como MD5 ou SHA-1 para esse caso.
