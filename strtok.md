```cpp
   ca_url = ca_url + 7;  /*remove the 'http://' header*/
    str_tok_container = strtok (ca_url,":/");
    if(str_tok_container != NULL)
    {
        strutil_strcpy(ca_host, str_tok_container, CSBIMPL_MAX_FILE_LEN);
    }
    else
    {
        return -1;
    }
    str_tok_container = strtok (NULL,":/");
    if (str_tok_container != NULL)
    {
        strutil_strcpy(ca_port, str_tok_container, CSBIMPL_MAX_FILE_LEN);

    }
    str_tok_container = strtok (NULL,":/");
    strutil_strcpy(ca_path, str_tok_container, CSBIMPL_MAX_FILE_LEN);

```