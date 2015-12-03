**Welcome to the Pomo-WS-SAP wiki!**


using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Services;
using System.Xml;
using System.Net;
using System.IO;

namespace WSSAP
{
    /// <summary>
    /// Description résumée de SAP
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // Pour autoriser l'appel de ce service Web depuis un script à l'aide d'ASP.NET AJAX, supprimez les marques de commentaire de la ligne suivante. 
    // [System.Web.Script.Services.ScriptService]
    public class SAP : System.Web.Services.WebService
    {

        [WebMethod]
        public string HelloWorld()
        {
            return "Hello World";
        }


        //[WebMethod]
        //public string CallWSSAP()
       // {
          //  return "SAP";
        //}


        //public static void CallWebService()
         [WebMethod]
        public string CallWSSAP(String client)
        {
            var _url = "http://asecc00.pomona-fr.grp:8020/sap/bc/srt/rfc/sap/zws_nomalys_coord_gps/500/zws_nomalys_coord_gps/zws_nomalys_coord_gps";
            var _action = "http://asecc00.pomona-fr.grp:8020/sap/bc/srt/rfc/sap/zws_nomalys_coord_gps/500/zws_nomalys_coord_gps/zws_nomalys_coord_gps";

            XmlDocument soapEnvelopeXml = CreateSoapEnvelope(client);
            HttpWebRequest webRequest = CreateWebRequest(_url, _action);
            InsertSoapEnvelopeIntoWebRequest(soapEnvelopeXml, webRequest);

            // begin async call to web request.
            IAsyncResult asyncResult = webRequest.BeginGetResponse(null, null);

            // suspend this thread until call is complete. You might want to
            // do something usefull here like update your UI.
            asyncResult.AsyncWaitHandle.WaitOne();

            // get the response from the completed web request.
            string soapResult;
            using (WebResponse webResponse = webRequest.EndGetResponse(asyncResult))
            {
                using (StreamReader rd = new StreamReader(webResponse.GetResponseStream()))
                {
                    soapResult = rd.ReadToEnd();
                }
                //Console.Write(soapResult);
                return soapResult;
            }
        }

        private static HttpWebRequest CreateWebRequest(string url, string action)
        {
            HttpWebRequest webRequest = (HttpWebRequest)WebRequest.Create(url);
            webRequest.Headers.Add("SOAPAction", action);
            webRequest.ContentType = "text/xml;charset=\"utf-8\"";
            webRequest.Accept = "text/xml";
            webRequest.Method = "POST";
            return webRequest;
        }

        //0000145062
        private static XmlDocument CreateSoapEnvelope(String client)
        {
            XmlDocument soapEnvelop = new XmlDocument();
            String fichierXml=@"<soapenv:Envelope xmlns:soapenv=""http://schemas.xmlsoap.org/soap/envelope/"" xmlns:urn=""urn:sap-com:document:sap:soap:functions:mc-style"">
   <soapenv:Header/><soapenv:Body><urn:ZCoordonneesGps><IvKunnr>";
            fichierXml +=client;
            fichierXml +="</IvKunnr><ZnomalysCoordGps><item><Vkorg>0</Vkorg><Kunnr>0</Kunnr><Werks>0</Werks><Zlati>0</Zlati><Zlong>0</Zlong></item></ZnomalysCoordGps></urn:ZCoordonneesGps></soapenv:Body></soapenv:Envelope>";
            soapEnvelop.LoadXml(fichierXml);
            return soapEnvelop;
        }

        private static void InsertSoapEnvelopeIntoWebRequest(XmlDocument soapEnvelopeXml, HttpWebRequest webRequest)
        {
            using (Stream stream = webRequest.GetRequestStream())
            {
                soapEnvelopeXml.Save(stream);
            }
        }


    }
}


