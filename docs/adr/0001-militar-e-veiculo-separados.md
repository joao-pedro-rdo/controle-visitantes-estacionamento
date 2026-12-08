# Militar e veículo com presenças separadas

Até aqui `Vehicles` guardava a pessoa e o carro juntos, e ler o QR do carro registrava a entrada do militar. A OM precisa saber separadamente quem está dentro e quais carros estão dentro, porque o militar pode sair a pé e deixar o carro, e outra pessoa pode sair com ele.

Decisão: **cada código registra só o que identifica**. O crachá registra a pessoa (`Entry`), o adesivo registra o veículo (`VehicleMovement`). O vínculo entre os dois é só de cadastro: um dono (militar ou permissionário) por veículo, no máximo.

Consequências:

- Quem chega dirigindo lê dois códigos. O resultado do adesivo mostra se o dono está dentro e oferece registrá-lo, sem fazer isso sozinho.
- O sistema não sabe quem dirigiu, só de quem é o carro.
- Falta de saída ou de entrada não bloqueia o portão: registra e avisa. A entrada aberta é encerrada como "saída não registrada".
- Veículo sem dono não registra. Quem já está dentro pode sair mesmo se o veículo, ou o dono, tiver sido inativado.
- Os QR já impressos de veículo e permissionário continuam valendo.

Considerado e deixado para depois: QR com código aleatório revogável e foto a cada passagem. Hoje o QR traz CPF ou placa em texto e **pode ser falsificado**; a proteção é a Guarda conferir a foto na tela.
