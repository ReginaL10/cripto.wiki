<> index.html X
C:> users bcasac>desktop>,. index.html>...

<!DOCTYPE html>
<html>
 <head>
  <Tittle> CoinMarketCap </tittle>
  <meta charset = "UTF-8">
</head>

<body>
<script>
   <script type = "text/javascript">
// my api key
var apikey = {
   key: 'SUA API KEY VEM AQUI:)'
}
//GET Fetch Requisition
Fetch (https://pro-api.coinmarketcap.com/v1/cryptocurrency/map?CMC_PRO_API_KEY='+
apikey.key)
.then((response){
if(response.ok)throw new Error('Error ao executar as requisicões, status+response.status);
return response.json);
})
.then((api)=>{
 console.log(api)
})
.catch((error)=>{
console.error(error.message);
});
</script>



</script>
</body>
</html>


