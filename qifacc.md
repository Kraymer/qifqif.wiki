> ***kifak /ki.fɛk/***
>   1. *loc.* lebanese slang (كيفك) for "how are you?".
>   2. *n.* your first interaction with qifqif. It creates `.qifqif.json` file by importing an external csv accounts file.

## Description

qifqif is shipped with qifacc, whose execution is independant and optional.  
It creates categories in qifqif configuration file by importing a csv file listing your accounts.  
For example, in *Gnucash*, such a csv file is obtained by clicking *File > Export > Export accounts*.

## Usage

    usage: qifacc [-h] [-d] [-f] [-i] CSV_ACCOUNTS_FILE    

    Init .qifqif.json file by importing categories from an accounts list in CSV format.
    Or update .qifqif.json file with missing categories if it already exists.   

    positional arguments:
      CSV_ACCOUNTS_FILE     .CSV file to process    

    optional arguments:
      -h, --help            show this help message and exit
      -d, --dry-run         dry-run mode: just print instead of writing file
      -f, --field           field that contains the account names to extract
      -i, --intermediate    create intermediate categories. eg if enabled, an account 'Expenses:Auto' will result
                            in two categories created