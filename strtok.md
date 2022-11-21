```cpp
  #include <iostream>
#define CSBIMPL_MAX_FILE_LEN 128

int strutil_strlen(const char *s, const int buff_size) {
    if (s == NULL) return -2;
    if (buff_size <= 0) return -2;

    int i = 0;
    while (i < buff_size && s[i] != '\0') i++;

    if (i == buff_size) {
        return -1;
    } else {
        return i;
    }
}

int strutil_strcpy(char *dst, const char *src, const int dst_size) {
    if (dst == NULL) return -2;
    if (src == NULL) return -2;
    if (dst_size <= 0) return -2;

    int src_len = strutil_strlen(src, dst_size);
    if (src_len == -1) {
        return -1;
    } else {
        memset(dst, 0, dst_size);
        for (int i = 0; i < src_len; ++i) dst[i] = src[i];
        return 0;
    }
}

int strutil_strcat(char *dst, const char *src, const int dst_size) {
    if (dst == NULL) return -2;
    if (src == NULL) return -2;
    if (dst_size <= 0) return -2;

    int src_len = strutil_strlen(src, dst_size);
    if (src_len == -1) {
        return -1;
    }

    int dst_len = strutil_strlen(dst, dst_size);
    if (dst_len == -1) {
        return -1;
    }

    if (src_len + dst_len >= dst_size) {
        return -1;
    }

    const int start_idx = dst_len;
    for (int i = 0; i < src_len; ++i) {
        dst[start_idx + i] = src[i];
    }

    return 0;
}


int main() {
    char ca_url_local[128] = "http://192.168.10.60:5000/pkiclient";
    char* ca_url = ca_url_local;
    char ca_host[CSBIMPL_MAX_FILE_LEN];
    char ca_port[CSBIMPL_MAX_FILE_LEN];
    char ca_path[CSBIMPL_MAX_FILE_LEN];
    char* str_tok_container;

    /* process global cfg to get CA info*/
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

    return 0;
}


```