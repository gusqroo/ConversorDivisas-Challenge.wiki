# Welcome to the ConversorDivisas-Challenge wiki!

Se utilizó la API de Apilayer - URL: https://apilayer.com/marketplace/exchangerates_data-api


		                        `Request request = new Request.Builder()
		                                .url("https://api.apilayer.com/exchangerates_data/convert?to=" + toLen + "&from=" + fromLen + "&amount=" + amount)
		                                .addHeader("apikey", "API KEY HERE")
		                                .method("GET", null)
		                                .build();`

Se utilizó una solución muy sencilla para editar los elementos Combobox, se utilizó la función substring:



                        `String from = comboboxFrom.getSelectedItem().toString();

                        String fromLen = from.toString().substring(0,3);

                        String to = comboboxTo.getSelectedItem().toString();

                        String toLen = to.toString().substring(0,3);`

Lo anterior para extraer los tres primeros caracteres de los elementos del combobox, por ejemplo: "USD - Dollar" - > y obtener solo "USD".