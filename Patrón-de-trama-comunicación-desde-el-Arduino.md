Información estática de la trama Arduino->APP y Arduino->RBPI

Formato: "Tag:Valor"

TRAMADATA = "[";
TRAMADATA += "TAM:" + temp + ",";
TRAMADATA += "HAM:" + humi + ",";
TRAMADATA += "DIS:" + dist + ",";
TRAMADATA += "ANA:" + analogData + ",";
TRAMADATA += "LIC:" + licor;
TRAMADATA += "]";

analogData = [A01:valor,A02:valor,...]
licor = [celltemp:valor,
        cellpres:valor,
        co2:valor,
        co2abs:valor,
        ivolt:valor,
        raw:valor]


