You can find the latest version of the CLI at this URL: https://github.com/rdfhdt/hdt-java/releases/latest

You need to download the [rdfhdt.tar.gz](https://github.com/rdfhdt/hdt-java/releases/latest/download/rdfhdt.tar.gz) file to get the CLI, this gzip file using the `tar -xzf rdfhdt.tar.gz` command.

You will need to add the `bin` directory to your path and you will have access to all the commands in your system.

You can then configure the java command with the `javaenv.sh` (Bash, Linux/MacOS), `javaenv.bat` (Batch, Windows) or `javaenv.ps1` (Powershell/Windows Powershell)

By default the CLI will use 1GB of RAM, but you can use more memory if required with the `JAVAOPTIONS` value

Using the `RDFHDT_COLOR` env variable, you can allow the CLI to use colors in the outputs of the commands, if your terminal allows it, don't mind having it! 😉

The commands are

- `hdt2rdf` - Dump an HDT file
- `hdtCat` - Cat multiple HDT files together
- `hdtInfo` - Extract the header of an HDT
- `hdtSearch` - Search triples in the HDT, will create an index with the `-index` argument for ??O ?P? queries if required
- `hdtVerify` - Verify the integrity of an HDT, the `-progress` argument can be used to display a progress bar
- `rdf2hdt` - Generate an HDT from a dataset

