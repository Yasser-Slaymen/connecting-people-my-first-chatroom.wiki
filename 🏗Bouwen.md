Daarvoor had hij geen ervaring met het bouwen van een chatroom, dus begon ik een HTML-pagina te maken en daarna heb ik ze  gestyled: ik paste NodeJs en zijn bibliotheken  toe, zoals Socked, Express  ejs van toepassing, wat ik heb toepast wat ik   leerde van mijn verleden Sprinter, zoals het minify css bestan ,compression.   

* Hier gebruik ik moment voor pakken de tijd en username en text


 
`
const moment = require('moment') 
  
function formatMessage(username,text) {  
   return {       
  username,      
   text,     
    time: moment().format('h:mm a')  
  
 } }  

 module.exports = formatMessage
`
