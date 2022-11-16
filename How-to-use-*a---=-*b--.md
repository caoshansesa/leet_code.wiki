``` cpp
#include <iostream>
#define CSBIMPL_MAX_FILE_LEN 128


int main() {
    char ca_url_local[128] = "http://192.168.10.60:5000/pkiclient";
    char* ca_url = ca_url_local;
    char issuer_path[CSBIMPL_MAX_FILE_LEN];
    char ca_host[CSBIMPL_MAX_FILE_LEN];
    char* ca_host_index;
    char ca_port[CSBIMPL_MAX_FILE_LEN];
    char* ca_port_index;
    char ca_path[CSBIMPL_MAX_FILE_LEN];
    char* ca_path_index;
    char* str_tok_container;
    	  for(int i = 0; i< CSBIMPL_MAX_FILE_LEN; i++)
	    {
	      int count = 0;
	      if (ca_url[0] != ':')
		{
		  *ca_host_index++ = *ca_url++;
		  count++;
		}
	      else
		{
            ca_url++;
            ca_host_index = ca_host_index - count;
		  count = 0;
		  break;
		}

	      if (ca_url[0] != '/')
		{
		  *ca_port_index++ = *ca_url++;
		  count++;
		}
	      else
		{
          ca_url++;
            ca_port_index = ca_port_index - count;
		  count = 0;
		  break;
		}

	      if (ca_url[0] != '/0')
		{
		  *ca_path_index++ = *ca_url++;
		  count++;
		}
	      else
		{
            ca_url++;
            ca_path_index = ca_path_index - count;
		  count = 0;
		  break;
		}
	    }

    return 0;
}

```