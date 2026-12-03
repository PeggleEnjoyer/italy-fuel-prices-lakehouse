# Data quality notes

## Station registry – "|" character inside values
Some values of `gestore` and `nome_impianto` contain the "|" character, which is
also the field separator. Standard CSV parsing shifts the columns (e.g. the province
code ends up in `latitudine`).
**Solution:** read the file as text, split on "|" and rebuild the fields using fixed
anchors: first field = id, last 4 fields = comune, provincia, latitudine, longitudine,
`tipo_impianto` = "Stradale"/"Autostradale". Rows parsed safely are flagged with
`parsed_ok = true`.

## Station registry – missing coordinates
A few stations have empty latitude and longitude in the source file.

## Both files – extraction date
The first line of each file ("Estrazione del YYYY-MM-DD") contains the reference date
of the data, which can differ from the download date. It is stored as `data_estrazione`.