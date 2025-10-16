# FortiGate DLP – Komplexní analýza pro enterprise a energetiku 2025

## Executive Summary

FortiGate DLP představuje dvoustupňové řešení skládající se ze síťové gateway DLP integrované do FortiOS a samostatného cloudového produktu FortiDLP pro endpoint ochranu. Akvizice Next DLP byla uzavřena 5. srpna 2024 ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-strengthens-top-tier-unified-sase-solution-with-acquisition-of-next-dlp](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-strengthens-top-tier-unified-sase-solution-with-acquisition-of-next-dlp)) s general availability FortiDLP oznámenou 30. října 2024 ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management)).

**Klíčové závěry:**
- **Architektura:** Dva separátní produkty vyžadující samostatné licence – FortiGate DLP (network/gateway) a FortiDLP (endpoint) ([https://securitymea.com/2024/11/18/fortinet-launches-dlp-and-insider-risk-management-solution-fortidlp/](https://securitymea.com/2024/11/18/fortinet-launches-dlp-and-insider-risk-management-solution-fortidlp/)) ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/))
- **Výkonnost:** SSL deep inspection způsobuje 36-62% pokles throughputu ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf)), ale Fortinet dosahuje nejnižší TCO v odvětví $2 per protected Mbps ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))
- **Cloud blind spots:** 60-70% provozu v remote-first organizacích mimo kontrolu bez FortiCASB/FortiSASE ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/)) ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html))
- **Česká lokalizace:** ❌ N/A – GUI pouze 8 jazyků (bez češtiny) ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)), dokumentace pouze anglicky ([https://docs.fortinet.com/product/fortigate/7.6](https://docs.fortinet.com/product/fortigate/7.6)), žádné předpřipravené vzory pro RČ/IČO ([https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention](https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention)) ([https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service))
- **Reference V4:** ❌ Žádné veřejné case studies pro energetiku v ČR/SR/PL/DE ([Comprehensive web search performed, no results found for ČR/SR/PL/DE energy sector](Comprehensive web search performed, no results found for ČR/SR/PL/DE energy sector))

---

## 1. Funkčnost, rozsah a technické možnosti

### 1.1 Architektura a funkcionalitní rozsah (FortiOS 7.6.4)

**FortiGate DLP (Network/Gateway DLP)**

Integrovaná funkce firewallu FortiGate fungující jako "data-in-motion" DLP řešení využívající deep packet inspection ([https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf)) ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/)). Architektura založená na komponentách: data types (predefined/custom patterns), dictionaries (kolekce patternů), EDM templates (external data feeds), sensors (matching logic ANY/ALL) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)).

**Klíčové technické charakteristiky:**
- **Režim:** Funguje výhradně v proxy módu (flow mode nepodporuje plnou DLP funkcionalitu) ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html))
- **Performance impact:** 36-62% pokles throughputu oproti IPS módu ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf))
- **File size limit:** Výchozí 10 MB, konfigurovatelný až 64 MB, hardwarové maximum 10% RAM ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings)) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options))
- **Podporované formáty:** 70+ formátů včetně PDF, DOCX, XLSX, ZIP, JPG, PNG ([https://docs.fortinet.com/document/fortigate/7.4.2/administration-guide/5347/protocol-options](https://docs.fortinet.com/document/fortigate/7.4.2/administration-guide/5347/protocol-options))
- **❌ Endpoint capabilities:** Žádné – nulová kontrola USB, tiskáren, clipboard, lokálních operací ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))

**FortiDLP (Endpoint DLP)**

Samostatné cloudově nativní SaaS řešení založené na Next DLP platformě, uvedené do general availability 30. října 2024 ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management)) ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/)). Poskytuje kompletní endpoint DLP s AI/ML capabilities ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)).

**Funkce:** ([https://2cnetworks.dk/wp-content/uploads/2025/02/fortidlp.pdf](https://2cnetworks.dk/wp-content/uploads/2025/02/fortidlp.pdf)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device)) ([https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring](https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring))
- **Device Control:** USB storage blocking s VID/PID/serial number filtering, Windows Portable Devices (WPD) control ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device))
- **Clipboard monitoring:** Copy/paste detection, evidence capture, empty clipboard action ([https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring](https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring))
- **File shadowing:** Screenshot capture při violations, file activity timeline ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)) ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799))
- **Behavior Analytics:** ML-powered User/Endpoint Activity Monitoring, MITRE ATT&CK mapping insider hrozeb ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- **Cloud connectors:** Microsoft SharePoint, OneDrive API-based monitoring ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- **Shadow AI Protection:** Monitoring použití GenAI tools (ChatGPT, Gemini) ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2024/fortinet-delivers-ai-enhanced-data-protection-and-insider-risk-management))

**Licencování FortiDLP:** ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf)) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/))
- **Standard:** Core DLP + device control + inline DLP (cca $51-107/endpoint/rok) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/))
- **Enterprise:** + Behavior Analytics + AI risk analysis + dynamic risk-adaptive policies (cca $600/endpoint pro 200-499 EP/5 let) ([https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/](https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/))
- **Managed:** Fully managed service ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf))
- **MOQ:** Minimální objednávka 100 endpointů s povinnou Best Practices Service první rok ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf))

**Comparitech hodnocení:** *"Fortinet metoda chrání pouze jeden výstupní bod. Nekontroluje USB disky ani tiskárny. Chybí monitorování dat v klidu a velká část technik proti náhodným únikům či insider hrozbám."* ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))

### 1.2 Podporované protokoly a datové kanály

**FortiGate DLP síťové protokoly:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))

**Flow-based inspection mode:**
- HTTP, HTTPS
- FTP
- IMAP, POP3, SMTP
- NNTP (news groups)
- CIFS/SMB

**Proxy-based mode (plná funkcionalita):**
- Všechny flow-mode protokoly
- **MAPI** (Microsoft Exchange)
- **SFTP/SCP** (pouze proxy mode)

**❌ Omezení:**
- MAPI není podporován ve flow módu ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- SFTP/SCP není podporován ve flow módu ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

**Cloud kanály – kritická mezera:**

FortiGate DLP **nemá nativní API konektory** pro M365, Google Workspace ani AWS S3 ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)). Inspekce cloud služeb vyžaduje jeden z následujících přístupů:

**1. SSL Deep Inspection (MITM proxy)**
- Vyžaduje routing provozu přes FortiGate ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection))
- Nutná distribuce FortiGate CA certifikátů všem endpointům ([https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/](https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/)) ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection))
- Vytváří privacy/legal komplikace ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection))
- **Omezení:** End-to-end šifrované aplikace (Signal, WhatsApp, Telegram) nelze inspektovat ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))

**2. FortiCASB (API-based monitoring)** – separátní licence ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- **Podporované služby:** Office 365 (OneDrive, SharePoint, Teams – kromě personal chats) ([https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365](https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)), Google Drive, Salesforce, Dropbox, Box ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- **Out-of-band:** Žádný dopad na výkon uživatelů ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- OAuth 2.0 authentication ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))

**3. FortiSASE (Cloud-native SASE)** – separátní licence ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- Inline CASB + DLP + SWG v jednom řešení ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- Universal ZTNA pro granular application access ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- **Vyžaduje routing veškerého trafficu přes FortiSASE POP** ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))

**4. FortiDLP endpoint agent**
- SharePoint & OneDrive Connector – API-based monitoring ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- Podporované události: upload, download, sharing, modification, deletion ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- **Nevyžaduje** FortiDLP agenta na zařízeních (cloud-based monitoring) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- Azure AD synchronizace pro user mapping ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))

**Oficiální Fortinet přiznání problému:**

> *"Názvy souborů se nezaznamenávají přesně v DLP logách pro cloudové služby jako Google Drive/SharePoint. Cloudové služby používají proprietární API. Pokud cloudová služba změní API bez oznámení, custom handling se stává zastaralým a názvy souborů se nezaznamenávají správně."* ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

Fortinet doporučení: *"Lepší blokovat podle typu souboru, ne podle vzoru názvu souboru."* ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

### 1.3 SSL/HTTPS inspekce a šifrované přenosy

**Technická implementace MITM:** ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection)) ([https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/](https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/)) ([https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf](https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf))

**Certificate Inspection** (základní) – kontrola SNI headeru před šifrováním, limitovaná viditelnost ([https://www.youtube.com/watch?v=oXLzq-K3J3w](https://www.youtube.com/watch?v=oXLzq-K3J3w)) ([https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf](https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf))

**Deep Inspection** (plná funkcionalita) – dešifrování, inspekce obsahu, re-encryption ([https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/](https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/)) ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection)) ([https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf](https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf))

**Proces:**
1. FortiGate vyjedná SSL session s klientem i serverem samostatně
2. Používá vlastní CA certifikát (Fortinet_CA_SSLProxy)
3. Vyžaduje distribuci CA na všechna zařízení ([https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf](https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf)) ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection))

**Podporované protokoly:**
- **HTTPS** – plná podpora ([https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection](https://docs.fortinet.com/document/fortigate/6.2.0/cookbook/929997/ssl-inspection)) ([https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/](https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/))
- **SMTPS, POP3S, IMAPS** – plná podpora ([https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/](https://www.fortinetguru.com/2016/06/other-security-profiles-considerations-fortinet-fortigate/2/))
- **SFTP/SCP** – pouze v proxy mode, komplexnější nastavení ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))

**Výkonnostní dopad SSL inspection:** ([https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf](https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf))

| Model | Firewall Throughput | SSL Inspection | Reduction |
|-------|---------------------|----------------|-----------|
| FortiGate-60F | 1.4 Gbps | 630 Mbps | 55% |
| FortiGate-100F | 2.6 Gbps | 1 Gbps | 62% |
| FortiGate-600F | 14 Gbps | 9 Gbps | 36% |
| FortiGate-240D | 4.5-6 Mpps | - | - |

SSL inspection může snížit propustnost až **o 60-70%** dle NSS Labs testů ([https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf](https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf)). Fortinet používá proprietární ASIC akceleraci (NP7) pro minimalizaci dopadu – **20x lepší výkon** než konkurence bez ASIC ([https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf](https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf)).

**Kritická poznámka Fortinet:** *"Performance and other metrics contained herein were attained in internal lab tests under ideal conditions, and actual performance and other results may vary."* ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf))

### 1.4 Funkční a licenční limity

**Velikostní omezení souborů:** ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings)) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options))
- **Default maximum:** 10 MB per soubor ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options))
- **Konfigurovatelný rozsah:** 10-64 MB ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options))
- **CLI konfigurace:** `set file-size <KB>` (pouze CLI, není v GUI) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))
- **Teoretické maximum:** 10% RAM (hardware dependent) ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings))
- **Database storage:** maximálně 4.3 TB dle modelu ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings))

**False negative riziko:** Soubory přesahující limit nejsou skenované, což vytváří potenciální blind spot ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I)). Password-protected archívy se buď zablokují celé, nebo projdou bez inspekce obsahu ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/)).

**Throughput limity:** ([https://www.avfirewalls.com/FortiGate-240D.asp](https://www.avfirewalls.com/FortiGate-240D.asp)) ([https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf](https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf))

Příklad FortiGate 240D:
- Firewall Throughput: 4.5-6 Mpps
- Concurrent Sessions: 1.4-3.2 Million TCP
- New Sessions/Sec: 77,000

SSL Inspection throughput range: 310 Mbps - 1+ Gbps (dle modelu) ([https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf](https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf))

**Licenční úrovně FortiGate DLP:**

**Základní FortiOS:**
- Základní DLP funkcionalita součástí FortiOS ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- Custom patterns, regex, dictionaries ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))

**FortiGuard DLP Service** (subscription): ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service)) ([https://www.fortinet.com/de/support/support-services/fortiguard-security-subscriptions/data-loss-prevention](https://www.fortinet.com/de/support/support-services/fortiguard-security-subscriptions/data-loss-prevention))
- **500+ predefined patterns:** drivers licenses, tax numbers, credit cards, bank statements, Canadian SIN ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service))
- Support různých zemí: USA states, Canadian provinces, mezinárodní identifikátory
- **❌ České formáty (RČ, IČO, DIČ) nejsou zahrnuty** ([https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service)) ([https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention](https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention))
- **Cena:** Typicky část Enterprise Protection Bundle (ENT) ([https://docs.fortinet.com/document/fortigate/7.4.4/ngfw-atp-deployment-guide/758568/services-and-licensing](https://docs.fortinet.com/document/fortigate/7.4.4/ngfw-atp-deployment-guide/758568/services-and-licensing)), samostatná cena není veřejná

**FortiDLP endpoint licensing:** ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf)) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/)) ([https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/](https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/))
- Standard vs Enterprise – viz sekce 1.1
- MOQ 100 endpointů
- Roční Best Practices Service povinná pro nové zákazníky

### 1.5 Podpora nestrukturovaných dat a custom patterns

**Metody klasifikace:** ([https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf)) ([https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf)) ([https://www.scribd.com/presentation/458953157/FortiGate-II-09-Data-Leak-Prevention-pptx](https://www.scribd.com/presentation/458953157/FortiGate-II-09-Data-Leak-Prevention-pptx))

1. **Described Content Matching (DCM)** – Keywords, regex patterns, hex patterns ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
2. **Exact Data Matching (EDM)** – Import CSV/TXT s až 32 sloupci ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4)), external feed URL pro dynamické updates ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
3. **Indexed Data Matching** – File fingerprinting ([https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/a5356393-84cf-11ef-a114-426f1170d998/DLP_7.6.0_Deployment_Brief.pdf))
4. **Microsoft Purview Integration (MPIP)** – Synchronizace sensitivity labels z Azure Information Protection ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels))

**Dictionary management:** ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
- Logical operators: ANY/ALL pro kombinaci patternů ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))
- Count-based triggering: match X nebo více výskytů ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))
- Proximity search: hledání related keywords v blízkosti patternu ([https://www.scribd.com/document/803060951/DLP-7-6-0-Deployment-Brief](https://www.scribd.com/document/803060951/DLP-7-6-0-Deployment-Brief))
- External feed URL pro dynamickou aktualizaci ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))

**České vzory – nutná custom implementace:**

FortiGuard DLP Service **oficiálně nepublikuje** specifickou podporu pro české vzory (rodné číslo, IČO) ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)). Je nutné vytvořit custom regex patterns:

```cli
config dlp data-type
  edit "czech-rodne-cislo"
    set pattern "\\b\\d{2}[0156]\\d{3}/\\d{4}\\b"
    set match-around "rodné číslo|RČ:"
  next
  edit "czech-ico"
    set pattern "\\b\\d{8}\\b"
    set match-around "IČO|IČ:|identifikační číslo"
  next
end
```

**Podpora diakritiky:** Regex engine podporuje Unicode, takže česká diakritika lze detekovat pomocí `[a-záčďéěíňóřšťúůýž]+` ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations)).

**Status:** ❌ N/A – není zveřejněno pro out-of-the-box české compliance templates pro NIS2 nebo českou legislativu. Vyžaduje manuální konfiguraci. ([https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/](https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/)) ([https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help](https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help)) ([https://www.nis-2-directive.com/Transposition/Czech_Republic.html](https://www.nis-2-directive.com/Transposition/Czech_Republic.html))

### 1.6 Integrace s externími klasifikačními systémy

**Microsoft Information Protection (MIP) / Azure Information Protection:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163))
- **Nativní integrace** prostřednictvím Azure SDN connector ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels))
- Synchronizace sensitivity labels z Microsoft Purview ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels))
- Podpora lokálních i remote MPIP labels ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels))
- **Vyžaduje:** proxy-based inspection mode a deep SSL inspection ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163))

**API integrace:** ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
- REST API pro import EDM templates ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
- FortiCASB API-based integrace s cloud službami ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- **❌ N/A:** Přímá integrace s konkurenčními DLP systémy (Forcepoint, Symantec) není dokumentována

**Ansible automation:**
- Support pro mass deployment přes Ansible playbooks ([https://docs.ansible.com/ansible/latest/collections/fortinet/fortios/fortios_dlp_exact_data_match_module.html](https://docs.ansible.com/ansible/latest/collections/fortinet/fortios/fortios_dlp_exact_data_match_module.html))

### 1.7 Endpoint DLP capabilities

**FortiGate DLP:** ❌ **NE** – je čistě network/gateway DLP ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

**FortiDLP** (samostatný produkt): ✅ **ANO** – plnohodnotný endpoint DLP ([https://2cnetworks.dk/wp-content/uploads/2025/02/fortidlp.pdf](https://2cnetworks.dk/wp-content/uploads/2025/02/fortidlp.pdf)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device)) ([https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring](https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring)) ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Device Control:** ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-console-user-guide/924880/block-usb-storage-device))
- USB storage device blocking (flash drives, external HDDs/SSDs, CD/DVD)
- VID/PID a serial number filtering
- Windows Portable Devices (WPD) control

**Clipboard monitoring:** ([https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring](https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring))
- Copy/paste detection mezi aplikacemi a webovými stránky
- Capture clipboard evidence pro vyšetřování
- Empty clipboard action při neoprávněném kopírování

**File shadowing a forensics:** ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Screenshot capture při policy violations
- File activity timeline
- Forensic evidence capture

---

## 2. Integrace s hybridní/cloud infrastrukturou

### 2.1 Nasazení ve firemní síti

**Deployment architektury:** ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/)) ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/)) ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup))

**High Availability (HA) režimy:** ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/)) ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup))
- **Active-Passive:** Jeden FortiGate aktivní, druhý v pohotovosti ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup))
- **Active-Active:** Load balancing TCP sessions, UDP/ICMP pouze na primary ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))
- **FGCP (FortiGate Cluster Protocol):** 2-4 jednotky, automatická synchronizace konfigurace ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- **FGSP (FortiGate Session Life Support Protocol):** Session synchronization mezi samostatnými jednotkami ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))

**Multi-site deployment:** ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/)) ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- HA cluster přes dark fiber/L2 link mezi lokacemi ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/))
- VRRP pro multi-site redundanci ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/))
- SD-WAN pro branch office ([https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html](https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html)) ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall)) ([https://finance.yahoo.com/news/fortinet-recognized-leader-2025-gartner-151100966.html](https://finance.yahoo.com/news/fortinet-recognized-leader-2025-gartner-151100966.html))

**DLP v HA prostředí:**
- DLP konfigurace je **automaticky synchronizovaná** v FGCP clusteru ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup)) ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- Session failover **nepodporuje** DLP inspekci pro UDP/ICMP ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))
- Active-Active HA nepodporuje session failover pro DLP ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))

**RTO/RPO:**
- FGCP cluster failover: řádově **sekundy** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup)) ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- Research publikace reportuje **91.8% reduction** v RTO oproti standalone díky HA ([https://www.researchgate.net/publication/373543175_High_Availability's_Implementation_on_the_Fortigate_Firewall_Using_SD-WAN_Zone_and_HA_Cluster_Active-Passive](https://www.researchgate.net/publication/373543175_High_Availability's_Implementation_on_the_Fortigate_Firewall_Using_SD-WAN_Zone_and_HA_Cluster_Active-Passive)) ([https://docs.selectel.ru/en/firewalls/fortigate/high-availability/](https://docs.selectel.ru/en/firewalls/fortigate/high-availability/))
- ❌ N/A – konkrétní RTO/RPO metriky pro DLP nejsou publikovány

### 2.2 Cloud workflow – Microsoft 365 a SaaS

**Kritické omezení FortiGate DLP:**

FortiGate DLP **NENÍ schopen** efektivně chránit workflow, kdy uživatel přistupuje MIMO on-prem infrastrukturu. Důvody: ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/)) ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/))

1. **Chybí visibility** do cloud-to-cloud traffic ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
2. **Nelze inspektovat** přímé připojení mobilní zařízení → Office 365 ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
3. **Blind spot** pro SaaS aplikace používané mimo síť (Dropbox, Google Drive, Slack) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Oficiální Fortinet přiznání:**

> *"Názvy souborů se nezaznamenávají přesně v DLP logách pro cloudové služby jako Google Drive/SharePoint. Cloudové služby používají proprietární API. Pokud cloudová služba změní API bez oznámení, custom handling se stává zastaralým a názvy souborů se nezaznamenávají správně."* ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

**Řešení pro cloud DLP:** ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))

**FortiDLP + Microsoft 365 integrace:** ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- **SharePoint & OneDrive Connector** – API-based monitoring
- Podporované události: upload, download, sharing, modification, deletion ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- **Nevyžaduje** FortiDLP agenta na zařízeních (cloud-based monitoring) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector))
- Podpora Microsoft Sensitivity Labels ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))
- Azure AD synchronizace ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))

**FortiCASB API-based monitoring:** ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365](https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365))
- Office 365 (OneDrive, SharePoint, Teams – kromě personal chats) ([https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365](https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365)) ([https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365](https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365))
- Google Drive, Salesforce, Dropbox, Box ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf))
- **Out-of-band** – žádný dopad na výkon uživatelů ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- OAuth 2.0 authentication ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- Compliance reporting: PCI DSS, HIPAA, GDPR, ISO 27001 ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf))

**FortiSASE (cloud-native SASE):** ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- Inline CASB + DLP + SWG v jediném řešení ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- Universal ZTNA pro granular application access ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- **Vyžaduje** routing veškerého trafficu přes FortiSASE POP ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))

**Dokumentované slepé body:** ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/)) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))

| Scénář | FortiGate DLP | Mitigation |
|--------|---------------|------------|
| Remote user → M365 direct | ❌ Žádná viditelnost | FortiSASE nebo VPN tunnel ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html)) |
| Mobile 4G/5G → cloud | ❌ Žádná viditelnost | FortiDLP endpoint agent ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)) |
| Cloud-to-cloud sync | ❌ Žádná viditelnost | FortiCASB API monitoring ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) |
| Personal cloud accounts | ❌ Žádná viditelnost | Application Control blocking ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) |
| Teams personal chats | ❌ Žádná viditelnost | Není řešení ([https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365](https://docs.fortinet.com/document/forticasb/21.4.0/deployment-guide/744715/deployment-procedures-for-office-365)) |

### 2.3 SFTP, E2E šifrované kanály

**Limity inspekce:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**SFTP/SSH:**
- **Pouze proxy-based mode** ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- Vyžaduje klíče/hesla pro dešifrování ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))
- **Praktický limit:** Komplikované nastavení, častý bypass uživateli ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**End-to-End šifrované kanály:** ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))
- **Signal, WhatsApp, Telegram** – **nelze inspektovat** (E2E encryption) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))
- **Private VPN tunely** třetích stran – **nelze inspektovat** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- **Peer-to-peer encrypted transfers** – **nelze inspektovat** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**VPN tunely:**
- FortiGate dokáže inspektovat vlastní SSL-VPN/IPsec tunely ([https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf](https://www.linkedin.com/pulse/deep-dive-ssl-inspection-fortigate-hemant-unune-bgypf))
- **Nelze** inspektovat tunnely třetích stran (NordVPN, ExpressVPN) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Workaround doporučení:**
- Kombinace endpoint DLP (FortiDLP) pro offline/VPN scénáře ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Blokování neautorizovaných VPN pomocí Application Control ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- ZTNA místo tradičního VPN pro granular kontrolu ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))

### 2.4 SIEM/SOAR integrace

**Export formáty a protokoly:** ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977)) ([https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942](https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942)) ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf))

**Syslog/CEF export:**
- **Native support** pro Syslog over TCP/UDP ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977)) ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))
- **CEF (Common Event Format)** pro Microsoft Sentinel ([https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942](https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942)) ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))
- Konfigurace: `config log syslogd setting` / `set format cef` ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))

**Podporované SIEM platformy:** ([https://support.perception-point.io/support/solutions/articles/44002549550-siem-integration](https://support.perception-point.io/support/solutions/articles/44002549550-siem-integration)) ([https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/](https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/)) ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977)) ([https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942](https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942))
- **Splunk** – dedicated deployment guide, Fortinet Add-on ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf))
- **IBM QRadar** – technical tip pro konfiguraci ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977))
- **Microsoft Sentinel** – CEF via AMA connector ([https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942](https://community.fortinet.com/t5/FortiGate-Azure-Technical/FortiGate-integration-with-Microsoft-Sentinel/ba-p/369942)) ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))
- **Generic Syslog** – Graylog, LogRhythm, ArcSight ([https://support.perception-point.io/support/solutions/articles/44002549550-siem-integration](https://support.perception-point.io/support/solutions/articles/44002549550-siem-integration))

**Granularita DLP logů:** ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- DLP event type, matched pattern, file hash
- Source/destination IP, user identity, protocol
- **Omezení:** Originální soubor/příloha **není** automaticky archivován do SIEM ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**FortiAnalyzer integrace:** ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric)) ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- **Dedikované DLP reporting** dashboards ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- DLP archiving – plné kopie souborů/emailů ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Quarantine repository ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Export pro forenzní analýzu ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**SOAR integrace:**
- ❌ **N/A** – není explicitně dokumentována přímá integrace s Cortex XSOAR, Palo Alto XSOAR, TheHive
- Možné workaround přes API a Syslog triggery ([https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/](https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/))

### 2.5 Forenzní evidence

**FortiAnalyzer DLP Archiving:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**Úrovně archivace:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- **Summary only:** metadata (sender, recipient, subject, size, URL)
- **Full archiving:** kompletní soubory, přílohy, webové stránky

**Chain-of-custody:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Audit trail s timestamps
- Evidence pro právní účely
- **Retention policies:** konfigurovatelná délka uchování

**Log retention:** ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf)) ([https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603](https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603))
- Model-dependent (FortiAnalyzer 1000F má rozsáhlou kapacitu) ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp))
- Typicky 35 dní analytics, 190-200 dní archives pro 6měsíční compliance ([https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603](https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603))
- Scalable storage – přidání disků ([https://www.avfirewalls.com/FortiManager-400E.asp](https://www.avfirewalls.com/FortiManager-400E.asp))

**FortiDLP forensics:** ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Screenshot capture při policy violation
- File activity timeline
- Clipboard evidence capture ([https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring](https://docs.fortinet.com/document/fortidlp-agent/12.2.3/fortidlp-agent-deployment-guide/332401/clipboard-monitoring))

**Export formáty:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf)) ([https://aws.amazon.com/marketplace/pp/prodview-wabutfmgsmt4s](https://aws.amazon.com/marketplace/pp/prodview-wabutfmgsmt4s))
- PDF, CSV, HTML reports
- **CEF/Syslog** pro třetí strany ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf)) ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))
- Scheduled automated reports

**Omezení FortiGate DLP:**
- Standardní FortiGate DLP **neukládá** originální dokumenty automaticky ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Vyžaduje FortiAnalyzer pro plnou forenzní funkcionalitu ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

### 2.6 Identity management

**Active Directory / Azure AD:** ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Detecting-Microsoft-Information-Protection-MIP-and/ta-p/198163)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/553411/sensitivity-labels))

**FortiGate integration:** ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))
- **FSSO (Fortinet Single Sign-On)** – AD integration
- LDAP authentication ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))
- RADIUS/TACACS+ support ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))

**FortiDLP integration:** ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))
- **Azure AD synchronizace** pro SharePoint/OneDrive monitoring
- User mapping based on primary email address ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))
- **Entra ID** (dříve Azure AD) integration ([https://learn.microsoft.com/en-us/purview/information-protection-client](https://learn.microsoft.com/en-us/purview/information-protection-client)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector))

**Role-based DLP policies:**
- Podpora group-based policies přes AD/LDAP ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))
- Dynamic access control based on user groups ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf)) ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))

**SSO support:** ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf)) ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- Single Sign-On pro ZTNA ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- FortiAuthenticator integration ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))

---

## 3. Compliance, reporting, audit

### 3.1 Legislativní šablony

**FortiGuard DLP Database:** ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service))
- **500+ predefined patterns** including:
  - Drivers licenses (USA states, Canadian provinces, various countries)
  - Tax numbers (multiple countries)
  - Credit cards (Visa, Mastercard, Amex, Discover)
  - Bank statements
  - Healthcare identifiers (Canadian PHIN, etc.)
  - Canadian SIN

**Regulatory compliance support:** ([https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html](https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html)) ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- Generic templates existují, ale **bez specifického českého zaměření**
- GDPR – general support, ne out-of-the-box české šablony ([https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html](https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html))
- ❌ **N/A – NIS2 české compliance templates nejsou zveřejněny** ([https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help](https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help)) ([https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive](https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive)) ([https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/](https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/))

**Fortinet NIS2 compliance:** ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot)) ([https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive](https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Whitepapers pro OT/energetiku v kontextu NIS2 ([https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive](https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive)) ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot))
- **Primárně zaměřené** na network security, ne DLP ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities)) ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot))
- SANS ICS 410 Reference Architecture ([https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive](https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive))
- Purdue Model implementation pro IT/OT segmentaci ([https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive](https://www.fortinet.com/blog/ciso-collective/navigating-nis-2-directive))
- NERC-CIP alignment pro energetický sektor ([https://www.fortinet.com/resources/cyberglossary/critical-infrastructure-protection](https://www.fortinet.com/resources/cyberglossary/critical-infrastructure-protection))

**GDPR compliance:** ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf))
- "Fortinet Data Privacy Practices" data sheet ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf))
- Regionální hosting dat (GCP Europe-West1, Belgie)
- Zákaznická data deletion on request
- Pseudonymizační postupy
- FortiGate Cloud má možnost "Use only EU servers for FortiGuard updates" ([https://docs.fortinet.com/document/fortigate/7.0.0/new-features/326523/use-only-eu-servers-for-fortiguard-updates-7-0-2](https://docs.fortinet.com/document/fortigate/7.0.0/new-features/326523/use-only-eu-servers-for-fortiguard-updates-7-0-2))

**Legislativní šablony dostupné:**
- ✅ GDPR (předpřipravené reporty, data residency, pseudonymizace)
- ✅ NIS2 (OT security, Purdue Model, incident reporting)
- ✅ ISO 27001 (Security Rating mapování) ([https://www.fortiguard.com/services/secr](https://www.fortiguard.com/services/secr))
- ✅ PCI-DSS (FortiAnalyzer templates) ([https://www.computingera.com/blog/computingera-blog-1/unlocking-the-power-of-fortianalyzer-a-comprehensive-guide-to-network-security-and-analytics-21](https://www.computingera.com/blog/computingera-blog-1/unlocking-the-power-of-fortianalyzer-a-comprehensive-guide-to-network-security-and-analytics-21)) ([https://www.avfirewalls.com/fortianalyzer-series.asp](https://www.avfirewalls.com/fortianalyzer-series.asp))
- ✅ NERC-CIP (energy/critical infrastructure) ([https://www.fortinet.com/resources/cyberglossary/critical-infrastructure-protection](https://www.fortinet.com/resources/cyberglossary/critical-infrastructure-protection))
- ❌ **Česká legislativa: N/A – není zveřejněno** (lze vytvořit custom policies)

**Workaround pro českou legislativu:**
- Manuální vytvoření custom dictionaries a regex patterns pro IČO, RČ ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
- Import external feeds s českými daty ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))

### 3.2 Customizace politik

**Multi-language support:** ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))

**Dictionary management:**
- Kombinace keywords, regex, hex patterns ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
- **Logical operators:** ANY/ALL pro dictionary entries ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))
- **Count-based triggering:** match X nebo více výskytů ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))

**Import/Export:**
- EDM templates – import CSV/TXT ze external server ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
- **External feed URL** – dynamické updates ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
- Ansible automation support pro mass deployment ([https://docs.ansible.com/ansible/latest/collections/fortinet/fortios/fortios_dlp_exact_data_match_module.html](https://docs.ansible.com/ansible/latest/collections/fortinet/fortios/fortios_dlp_exact_data_match_module.html))
- Export/import JSON konfigurací

**Limitations:**
- Mnoho DLP konfigurací **pouze v CLI**, ne v GUI ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))
- FortiManager má separátní DLP management interface ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))

### 3.3 Reporting a granularita výstupů

**FortiAnalyzer DLP Reports:** ([https://video.fortinet.com/products/fortiadc-e/4.2/fortianalyzer-reporting-overview](https://video.fortinet.com/products/fortiadc-e/4.2/fortianalyzer-reporting-overview)) ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**Dashboards:** ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention))
- Top protocols by DLP occurrences
- Top DLP events (table view)
- Top DLP profile hits
- Severity-based filtering

**Export formáty:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf)) ([https://aws.amazon.com/marketplace/pp/prodview-wabutfmgsmt4s](https://aws.amazon.com/marketplace/pp/prodview-wabutfmgsmt4s))
- PDF, CSV, HTML reports
- **CEF/Syslog** pro třetí strany ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf)) ([https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device](https://learn.microsoft.com/en-us/azure/sentinel/unified-connector-cef-device))
- Scheduled automated reports

**Granularita:** ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Per-user, per-protocol, per-policy reporting
- File hash, size, type ([https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- **Omezení:** Cloud service file names mohou být nesprávně logované kvůli proprietárním API ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

**Compliance-ready reporting:**
- SOX, GDPR, PCI, HIPAA, NIST, ISO27001 templates (FortiCASB) ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf))
- **FortiGate DLP** – generické reporting, vyžaduje customizaci pro specifické compliance ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention))

**Security Rating Service:** ([https://www.fortiguard.com/services/secr](https://www.fortiguard.com/services/secr))
- Mapování na CIS CSC, PCI DSS, ISO27001 a IEC 62443

### 3.4 Alerting a workflow

**Real-time alerting:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**FortiAnalyzer:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Email alerts při DLP incidents
- SNMP traps
- Syslog forwarding to SIEM ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977)) ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf))

**FortiDLP:** ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Real-time notifications
- User coaching při policy violation ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- **AI assistant** pro incident summarization ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/))

**Incident workflow:**
- ❌ **N/A** – není dokumentován plnohodnotný ticketovací systém
- Možná integrace přes SIEM → SOAR → ticketing system ([https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/](https://www.castelis.com/en/news/cloud-en/configure-microsoft-sentinel-for-a-modern-soc/))

### 3.5 Retence a management logů

**FortiAnalyzer storage:** ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp)) ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))

**Kapacita:**
- Model-dependent (1000F má rozsáhlou kapacitu) ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp))
- Scalable storage – přidání disků ([https://www.avfirewalls.com/FortiManager-400E.asp](https://www.avfirewalls.com/FortiManager-400E.asp))

**Retention policies:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf)) ([https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603](https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603))
- Konfigurovatelná doba uchování
- Typicky 35 dní analytics, 190-200 dní archives ([https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603](https://community.fortinet.com/t5/FortiAnalyzer/Technical-Tip-Analytic-and-Archived-Log-retention-periods/ta-p/192603))
- Automatické archivování starých logů

**Anonymizace:**
- ❌ **N/A** – není explicitně dokumentována automatická anonymizace pro dlouhodobé uchování

**Data Lake export:** ([https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf](https://commoncriteriaportal.org/files/epfiles/Fortinet%20FortiAnalyzer%20ST%20v1.0.pdf))
- Možnost exportu do external storage
- Syslog forwarding pro long-term archival ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977))

---

## 4. Výkonnost, architektura, SLA, provoz

### 4.1 Typické a maximální metriky

**Performance charakteristiky (příklady modelů):** ([https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf](https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf)) ([https://www.avfirewalls.com/FortiGate-240D.asp](https://www.avfirewalls.com/FortiGate-240D.asp))

**FortiGate-60F:**
- Firewall Throughput: 1.4 Gbps
- SSL Inspection: 630 Mbps (55% reduction)

**FortiGate-100F:**
- Firewall Throughput: 2.6 Gbps
- SSL Inspection: 1 Gbps (62% reduction)

**FortiGate-240D:** ([https://www.avfirewalls.com/FortiGate-240D.asp](https://www.avfirewalls.com/FortiGate-240D.asp))
- Firewall Throughput: 4.5-6 Mpps
- Concurrent Sessions: 1.4-3.2 Million TCP
- New Sessions/Sec: 77,000

**FortiGate-600F:**
- Firewall Throughput: 14 Gbps
- SSL Inspection: 9 Gbps (36% reduction)

**SSL Inspection Impact:** ([https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf](https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf))
- Průměrný dopad: **60-70% snížení throughput** (dle NSS Labs) ([https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf](https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf))
- FortiGate s ASIC akcelerací: **20x lepší výkon** než konkurence bez ASIC ([https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf](https://sapinsider.org/wp-content/uploads/2022/03/Fortinet-Security-Solutions-for-SAP-S4HANA.pdf))
- SSL Inspection throughput range: **310 Mbps - 1+ Gbps** (dle modelu) ([https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf](https://www.exclusive-networks.com/sk/wp-content/uploads/sites/41/2022/07/Fortinet_Product_Matrix-1.pdf))

**DLP-specific impact:**
- ❌ **N/A** – nejsou publikovány specifické metriky pro DLP throughput
- DLP inspekce přidává další latenci nad SSL inspection ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))
- Proxy mód vyžaduje **kompletní bufferování souborů** ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings))

**Škálování:**
- Active-Active HA pro load balancing TCP sessions ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))
- **Omezení:** Active-Active **nepodporuje** session failover pro DLP ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))
- High-end modely podporují 100Gbps+ s NP7 ASIC (FortiGate 6000F, 1000F, 3200F, 4800F) ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2018/fortigate-6000f-ngfw](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2018/fortigate-6000f-ngfw)) ([https://www.fortinet.com/blog/business-and-technology/hyperscale-security-enables-the-art-of-whats-possible](https://www.fortinet.com/blog/business-and-technology/hyperscale-security-enables-the-art-of-whats-possible))

**NSS Labs 2018 testing:**
- FortiGate 500E **překročilo vendor claims o 30%** (6,753 Mbps actual vs 5,200 Mbps claimed) ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))
- Jediný vendor s pozitivní odchylkou mezi testovanými ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))

### 4.2 Licenční modely a TCO

**NSS Labs TCO Report 2018:** ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))

Fortinet: **$2 per protected Mbps** (nejnižší v odvětví) ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))

**Srovnání TCO:**
- Fortinet: $2/Mbps
- SonicWall: $4/Mbps
- Forcepoint: $6/Mbps
- Palo Alto: $7/Mbps
- Cisco: $28/Mbps
- Check Point: $57/Mbps

**3-year TCO pro 5 zařízení:** $59,858 ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))

**Forrester Total Economic Impact:**
- **318% ROI** s payback <6 měsíců pro Data Center cybersecurity ([https://www.fortinet.com/products/next-generation-firewall](https://www.fortinet.com/products/next-generation-firewall))

**FortiGate pricing model:** ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf)) ([https://www.fortinet.com/jp/resources/cyberglossary/sd-wan-costs](https://www.fortinet.com/jp/resources/cyberglossary/sd-wan-costs))

**NSS Labs závěr:** Fortinet má nejnižší TCO ze všech 10 testovaných vendorů ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf)).

**FortiDLP pricing:** ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/)) ([https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/](https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/)) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/))

Příklady (informativní ceny USD):
- **Standard:** ~$51-107/endpoint/year (závisí na počtu) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/)) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/))
- **Enterprise:** ~$600/endpoint pro 200-499 endpoints/5 years ([https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/](https://datacenter360.ca/shop/unified-sase/ai-powered-security/license-for-fortinet-fortidlp-managed-enterprise-subscription-5-year-managed-fortidlp-enterprise-subscription-for-200-499-endpoints-includes-managed-cloud-native-enterprise-dlp-insider-risk-and-saa/))
- **Škálovatelné tier pricing:** lepší cena pro větší objemy ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/)) ([https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/](https://www.insight.com/en_US/shop/product/FC310DLPEP10970236/fortinet/FC3-10-DLPEP-1097-02-36/Fortinet-FortiDLP-Standard-subscription-license-3-years-+-FortiCare-Premium-5001999-endpoints/))

**TCO faktory:** ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-the-true-cost-of-ownership.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-the-true-cost-of-ownership.pdf)) ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))
- Subscription services costs
- Management overhead (FortiManager/EMS licensing)
- Training a certifikace ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048](https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048)) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- FortiGuard Security Services subscription ([https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html](https://www.firewalls.com/fortigate-90g-1-year-fortiguard-data-loss-prevention-service.html))

**Příklady TCO pro firmy:** ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-the-true-cost-of-ownership.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-the-true-cost-of-ownership.pdf))
- 100 uživatelů: ~$10K-30K (Year 1-5 cumulative)
- 500 uživatelů: ~$100K-300K (Year 1-5 cumulative)
- **Poznámka:** Čísla jsou ilustrativní z UC TCO comparisons, ne specifická DLP data

**Licensing reality:**
- FortiGate DLP vyžaduje **Enterprise Protection Bundle** (ENT) ([https://docs.fortinet.com/document/fortigate/7.4.4/ngfw-atp-deployment-guide/758568/services-and-licensing](https://docs.fortinet.com/document/fortigate/7.4.4/ngfw-atp-deployment-guide/758568/services-and-licensing)), ne standalone licenci
- FortiDLP endpoint má **MOQ 100 endpointů** s mandatory Best Practices Service první rok ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortidlp.pdf))
- Přesné ceny nejsou veřejné – nutný vendor quote

### 4.3 Architecture options

**On-prem:** ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Physical FortiGate appliances
- FortiDLP agent + on-prem FortiEMS ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Rugged modely (např. FortiGate Rugged 70F) pro OT prostředí ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-expands-ot-security-platform-to-strengthen-protection-for-critical-infrastructure](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-expands-ot-security-platform-to-strengthen-protection-for-critical-infrastructure))

**Cloud:** ([https://cloud.google.com/architecture/partners/fortigate-architecture-in-cloud](https://cloud.google.com/architecture/partners/fortigate-architecture-in-cloud))
- FortiGate VM v public/private cloud
- FortiSASE – cloud-native SASE ([https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf](https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))

**Hybrid:** ([https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf](https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- FortiGate on-prem + FortiSASE pro remote users
- FortiDLP (cloud-managed) + FortiGate network DLP ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Cloud DLP add-ons:**
- FortiCASB API-based CASB pro SaaS monitoring ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- FortiSASE includes Cloud API CASB & DLP license ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))

### 4.4 HA/DR režimy

**RTO/RPO:**
- ❌ **N/A** – nejsou publikovány konkrétní RTO/RPO metriky pro DLP
- FGCP cluster failover: **sekundy** (general HA) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/900885/ha-active-passive-cluster-setup)) ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- Research: **91.8% reduction** v RTO díky HA clustering ([https://www.researchgate.net/publication/373543175_High_Availability's_Implementation_on_the_Fortigate_Firewall_Using_SD-WAN_Zone_and_HA_Cluster_Active-Passive](https://www.researchgate.net/publication/373543175_High_Availability's_Implementation_on_the_Fortigate_Firewall_Using_SD-WAN_Zone_and_HA_Cluster_Active-Passive)) ([https://docs.selectel.ru/en/firewalls/fortigate/high-availability/](https://docs.selectel.ru/en/firewalls/fortigate/high-availability/))
- Active-Active: kontinuální dostupnost TCP sessions ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))

**Disaster Recovery:** ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/))
- Multi-site HA přes L2 link
- Configuration backup přes FortiManager ([https://docs.fortinet.com/document/fortimanager/7.6.4/administration-guide/703251/adding-fortianalyzer-devices-using-a-fabric-connection](https://docs.fortinet.com/document/fortimanager/7.6.4/administration-guide/703251/adding-fortianalyzer-devices-using-a-fabric-connection)) ([https://www.avfirewalls.com/FortiManager-400E.asp](https://www.avfirewalls.com/FortiManager-400E.asp))
- **Omezení:** DLP archival data na FortiAnalyzer vyžadují separátní HA/DR ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp))

### 4.5 SLA, lokalizace, podpora

**Dokumentace:** ([https://docs.fortinet.com/product/fortigate/7.6](https://docs.fortinet.com/product/fortigate/7.6)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))
- Rozsáhlá anglická dokumentace (FortiOS 7.6) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations)) ([https://docs.fortinet.com/product/fortigate/7.6](https://docs.fortinet.com/product/fortigate/7.6)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))
- **Česká lokalizace GUI:** částečná (základní interface) ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- **Česká dokumentace:** minimální, primárně anglicky ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))

**Jazyková podpora FortiOS:** ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)) ([https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563](https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563))
- **Podporováno 8 jazyků:** angličtina, francouzština, španělština, portugalština, japonština, tradiční čínština, zjednodušená čínština, korejština
- **❌ Čeština NENÍ v seznamu** ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)) ([https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563](https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563))
- FortiManager a FortiAnalyzer mají identické jazykové omezení ([https://help.fortinet.com/fa/faz50hlp/56/5-6-7/Content/FMG-FAZ/0900_Administrators/0800_Admin%20Settings/0600_GUI%20Language.htm](https://help.fortinet.com/fa/faz50hlp/56/5-6-7/Content/FMG-FAZ/0900_Administrators/0800_Admin%20Settings/0600_GUI%20Language.htm))

**Český support:** ([https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048](https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048)) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))

**Fortinet v ČR:**
- Organizační složka: Praha, Bucharova 2641/14 ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- IČO: 24829102 ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- 100-199 zaměstnanců ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- Registry partnerů v ČR ([https://partnerportal.fortinet.com/directory/search?l=Czech+Republic](https://partnerportal.fortinet.com/directory/search?l=Czech+Republic))

**Certifikované školení v ČR:** ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/)) ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048](https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048))
- FortiGate Administrator: 67,000 Kč + DPH (4 dny) ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025))
- NSE4 FortiGate Security I: 49,000 Kč (3 dny) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE4 FortiGate Security II: 33,000 Kč (2 dny) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE5 FortiManager: 1,400 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE6 FortiMail: 2,100 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE7 FortiGate III: 2,100 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- Certifikovaní lektoři s Fortinet Certified Trainer ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048](https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048))

**DLP-specific training:**
- ❌ **N/A** – dedikovaný DLP kurz není nabízen v ČR ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- DLP je součást FortiGate Administrator kurzu (omezený rozsah) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025))

**FortiDLP training:**
- Online video tutorials (anglicky) ([https://video.fortinet.com/watch/fortidlp-training-policy-configuration](https://video.fortinet.com/watch/fortidlp-training-policy-configuration)) ([https://video.fortinet.com/trending/fortidlp-overview-anticipate-and-prevent-data-theft](https://video.fortinet.com/trending/fortidlp-overview-anticipate-and-prevent-data-theft)) ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799))
- **Není nabízen** jako standalone kurz v ČR

**SLA úrovně:**
- **FortiCare Premium** – vyšší SLA, 4h hardware replacement ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-forticare.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-forticare.pdf))
- **FortiCare Standard** – základní podpora
- ❌ **N/A** – specifické SLA metriky nejsou veřejné
- 24×7 globální podpora ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-forticare.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-forticare.pdf))

**DLP signature updates:**
- FortiGuard DLP service – pravidelné updates ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/287510/fortiguard-dlp-service))
- **Četnost není specifikována** veřejně

---

## 5. Lokalizace, compliance v češtině, customizace

### 5.1 Dostupnost v češtině

**Konzole:**
- **❌ Částečná** česká lokalizace GUI ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- FortiOS podporuje pouze 8 jazyků (angličtina, francouzština, španělština, portugalština, japonština, tradiční čínština, zjednodušená čínština, korejština) ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)) ([https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563](https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563))
- **Čeština není v seznamu** ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)) ([https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563](https://community.fortinet.com/t5/FortiGate/Technical-Note-How-to-change-the-preferred-language-of-the/ta-p/191563))
- Většina advanced DLP funkcí pouze v angličtině ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))
- CLI primárně anglicky ([https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings](https://docs.fortinet.com/document/fortigate/7.0.0/cli-reference/442620/config-dlp-settings)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))

**Dokumentace:**
- **Anglicky** – kompletní dokumentace ([https://docs.fortinet.com/product/fortigate/7.6](https://docs.fortinet.com/product/fortigate/7.6)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/338478/advanced-dlp-configurations)) ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))
- **Česky** – minimální, základní deployment guides
- Jediný nalezený český zdroj je komunitní tutoriál na samuraj-cz.com (nezávislý third-party) ([https://www.samuraj-cz.com/en/article/fortinet-fortigate/](https://www.samuraj-cz.com/en/article/fortinet-fortigate/))
- ❌ **N/A** – český DLP-specific guide neexistuje

**Podpora:**
- Fortinet ČR organizační složka v Praze ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))
- Support desk: pravděpodobně anglicky/česky (není veřejně specifikováno) ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))

### 5.2 Schopnost detekce českých údajů

**Out-of-the-box:**
- **❌ NE** – FortiGuard DLP Database neobsahuje české vzory ([https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/287510/fortiguard-dlp-service)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service))
- Podporované: kanadské SIN, US SSN, mezinárodní drivers licenses ([https://docs.fortinet.com/document/fortiadc/7.4.8/handbook/93566/configuring-a-dlp-dictionary-object](https://docs.fortinet.com/document/fortiadc/7.4.8/handbook/93566/configuring-a-dlp-dictionary-object)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service))

**Custom patterns pro ČR:** ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4)) ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))

**Rodné číslo:**
```regex
[0-9]{2}(0[1-9]|1[0-2]|5[1-9]|6[0-2])(0[1-9]|[12][0-9]|3[01])[0-9]{3,4}
```

**IČO (8 číslic):**
```regex
[0-9]{8}
```

**Diakritika:**
- UTF-8 support v keyword patterns ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))
- Regex s Unicode character classes ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles))
- **Testing doporučeno** – diakritika může způsobit issues v různých encodings

**EDM pro české databáze:** ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
- Import CSV se jmény, adresami, RČ, IČO ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))
- External feed URL pro dynamické updates ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))
- **Maximum 32 sloupců** per EDM template ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/870195/exact-data-matching))

**Status:** ❌ **N/A – není zveřejněno** pro out-of-the-box české compliance templates. Vyžaduje manuální konfiguraci. ([https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/](https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/)) ([https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help](https://www.cybersecurityhub.cz/en/news/articles/czech-cybersecurity-act-nis2-directive-what-awaits-you-and-how-we-can-help)) ([https://www.nis-2-directive.com/Transposition/Czech_Republic.html](https://www.nis-2-directive.com/Transposition/Czech_Republic.html))

### 5.3 Školení a PoC podpora

**Certifikované kurzy v ČR:** ([https://www.pumpedu.cz/en/fortigate-trainings-c744](https://www.pumpedu.cz/en/fortigate-trainings-c744)) ([https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048](https://www.skoleni.cz/kurzy/pocitacove-a-it-kurzy-id-39/fortigate-trainings-en-id-4342048)) ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))

**Základní certifikace:**
- FortiGate Administrator (4 dny): 67,000 Kč ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025))
- NSE4 FortiGate I Security (3 dny): 49,000 Kč ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE4 FortiGate II Infrastructure (2 dny): 33,000 Kč ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))

**Advanced certifikace:**
- NSE5 FortiManager: 1,400 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE6 FortiMail: 2,100 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- NSE7 FortiGate III: 2,100 EUR ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))

**DLP-specific training:**
- ❌ **N/A** – dedikovaný DLP kurz není nabízen v ČR ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025)) ([https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925](https://www.educity.cz/kurzy?coursesmenuitem=101&topic2=4268925)) ([https://www.datascript.cz/en/courses/fortinet/](https://www.datascript.cz/en/courses/fortinet/))
- DLP je součást FortiGate Administrator kurzu (omezený rozsah) ([https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025](https://www.dns.cz/infohub/udalosti/fortigate-administrator-certified-training-4-2025))

**FortiDLP training:**
- Online video tutorials (anglicky) ([https://video.fortinet.com/watch/fortidlp-training-policy-configuration](https://video.fortinet.com/watch/fortidlp-training-policy-configuration)) ([https://video.fortinet.com/trending/fortidlp-overview-anticipate-and-prevent-data-theft](https://video.fortinet.com/trending/fortidlp-overview-anticipate-and-prevent-data-theft)) ([https://video.fortinet.com/watch/799](https://video.fortinet.com/watch/799))
- **Není nabízen** jako standalone kurz v ČR

**PoC podpora:**
- ❌ **N/A** – veřejné informace o strukturovaném PoC programu nejsou dostupné
- Doporučení: kontakt Fortinet ČR nebo partneři pro individuální PoC ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka))

---

## 6. Reference, energetika/KI, reálné zkušenosti

### 6.1 Reference nasazení

**Energetika/Critical Infrastructure:** ([https://www.lvt.com/blog/improving-energy-sector-security-a-holistic-approach-to-critical-infrastructure-protection](https://www.lvt.com/blog/improving-energy-sector-security-a-holistic-approach-to-critical-infrastructure-protection)) ([https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/](https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/)) ([https://energy.ec.europa.eu/system/files/2017-03/eecsp_report_final_0.pdf](https://energy.ec.europa.eu/system/files/2017-03/eecsp_report_final_0.pdf)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))

**Fortinet OT Security Platform pro energetiku:** ([https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/](https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Zabezpečení power plants, renewables, substations ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Ochrana smart grid, distributed energy resources ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- **FortiGuard OT Security Service:** 3,300+ OT protocol rules, 750+ OT IPS rules ([https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/](https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/))

**USA energetický sektor:**

**Diversified Energy Company (DEC)** ([https://www.fortinet.com/uk/customers/diversified-energy](https://www.fortinet.com/uk/customers/diversified-energy)) – Appalachian natural gas producer:
- FortiGate VM + FortiGate Cloud deployment
- Dramatic cost savings, vytěsnění MPLS/fyzických firewallů
- "Single pane of glass" napříč tisíci sites
- IT-OT convergence a zero-trust architektura

**Major Electric Power Station – Midwest U.S.** ([https://www.fortinet.com/customers/electricity-providers](https://www.fortinet.com/customers/electricity-providers)) – Regionální electricity provider:
- Multi-year FortiGate NGFW deployment
- Quote: *"Fortinet Security Fabric poskytl širokou viditelnost, centrální kontrolu a automatizaci potřebnou k ochraně infrastruktury."*

**Evropské energie (mimo V4):**
- **Falu Energi & Vatten** (Švédsko) – utility s Fortinet Security Fabric ([https://www.fortinet.com/customers/electricity-providers](https://www.fortinet.com/customers/electricity-providers))
- **Capital Energy** (Španělsko) – renewable energy na GCP + Fortinet ([https://www.fortinet.com/customers/electricity-providers](https://www.fortinet.com/customers/electricity-providers))

**Ostatní sektory s reference:** ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf)) ([https://www.avfirewalls.com/case-study-the-guidance-center.asp](https://www.avfirewalls.com/case-study-the-guidance-center.asp))

**Školství:**
- US School District (375K+ uživatelů) – FortiSASE deployment ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf))

**Healthcare:**
- The Guidance Center, Long Beach – FortiSASE pro remote users ([https://www.avfirewalls.com/case-study-the-guidance-center.asp](https://www.avfirewalls.com/case-study-the-guidance-center.asp))
- Health System, US East Coast (500+ lokací) – Unified SASE ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf))

**Veřejná správa:**
- Middle Eastern Customs Agency (1,000+ zaměstnanců) – 60% cost reduction ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf))

**Infrastruktura:**
- Turkish Airport Operator (50+ airports, 20 zemí) – FortiSASE ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf))

**KRITICKÁ MEZERA: Česko, Slovensko, Polsko, Německo**

**❌ ŽÁDNÉ veřejně dostupné case studies** pro energetiku nebo kritickou infrastrukturu z České republiky, Slovenska, Polska ani Německa nebyly nalezeny ([Comprehensive web search performed, no results found](Comprehensive web search performed, no results found)) ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf)). Tento nedostatek regionálních referencí komplikuje due diligence pro organizace vyžadující ověřitelné zkušenosti z podobného regulatorního prostředí (NIS2, GDPR, lokální legislativa).

**Poznámka:** Fortinet má organizační složku v ČR a partnery v regionu ([https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka](https://www.finmag.cz/obchodni-rejstrik/ares/24829102-fortinet-organizacni-slozka)) ([https://partnerportal.fortinet.com/directory/search?l=Czech+Republic](https://partnerportal.fortinet.com/directory/search?l=Czech+Republic)), ale absence veřejných EU V4 case studies naznačuje buď omezené nasazení nebo NDA-vázané projekty.

### 6.2 Úspěchy a limity v reálném provozu

**Pozitivní zkušenosti (community feedback):** ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))

**File filtering:**
- Efektivní blokování archives a executables (.zip, .bat, .exe, .msi) ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))
- Funguje dobře s SSL Inspection enabled ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))

**Negativní zkušenosti a limity:** ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Complexity:**
- Mnoho konfigurací pouze v CLI ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))
- Chybí FortiManager interface pro některé DLP funkce ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))

**Cloud blind spots:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Google Drive, Dropbox – špatné logování file names kvůli proprietárním API ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- Cloud-to-cloud traffic nelze inspektovat ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**False positives:**
- ❌ **N/A** – konkrétní FP rate není publikována pro FortiGate DLP ([https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives)) ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives))
- FortiNDR FP rate: 0.25% (5/2000 files) – jako benchmark ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives))
- Community reports: varies by policy complexity ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Obfuscation bypass:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- DLP nelze detekovat encrypted/hashed data
- Útočníci mohou obejít DLP šifrováním před exfiltrací

**Performance impact:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- SSL inspection + DLP může způsobit user experience issues
- Doporučení: Active-Active HA pro rozložení zátěže ([https://www.scribd.com/document/832378117/73-High-Availability-Overview](https://www.scribd.com/document/832378117/73-High-Availability-Overview))

**Forrester 2018 Best Practices Research:** ([https://purplesec.us/learn/data-loss-prevention/](https://purplesec.us/learn/data-loss-prevention/))
- False positive challenges: *"Do not boil the ocean right out of the gate. Go for small wins instead of turning on every policy checkbox."*

### 6.3 Fortinet Security Fabric konsolidace

**"Vše od Fortinetu" výhody:** ([https://www.fortinet.com/blog/business-and-technology/fortinet-named-leader-in-the-forrester-wave-enterprise-firewall-solutions-q4-2024-report](https://www.fortinet.com/blog/business-and-technology/fortinet-named-leader-in-the-forrester-wave-enterprise-firewall-solutions-q4-2024-report)) ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))

**Integrace:** ([https://www.avfirewalls.com/FortiManager-400E.asp](https://www.avfirewalls.com/FortiManager-400E.asp)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))
- FortiGate + FortiAnalyzer + FortiManager = unified management
- FortiClient Fabric Agent – endpoint telemetry ([https://docs.fortinet.com/document/fortigate/5.4.0/cookbook/728878/adding-endpoint-control-to-the-security-fabric](https://docs.fortinet.com/document/fortigate/5.4.0/cookbook/728878/adding-endpoint-control-to-the-security-fabric)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/forticlient.pdf)) ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- FortiDLP integrace přes Security Fabric ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Centralizace:** ([https://www.avfirewalls.com/FortiManager-400E.asp](https://www.avfirewalls.com/FortiManager-400E.asp)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))
- Single-pane-of-glass management
- Consistent policies across devices
- Automated response workflows

**Nevýhody konsolidace:** ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Vendor lock-in:**
- Obtížná migrace na jiného DLP vendora
- Custom patterns a EDM templates nejsou přenositelné

**DLP funkcionalita:**
- FortiGate DLP je méně robustní než dedicated DLP řešení (Forcepoint, Symantec) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/)) ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software)) ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/))
- **Chybí** některé advanced features jako ML-based user behavior analysis (pouze v FortiDLP) ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

---

## 7. Limity, architektura, best practice

### 7.1 Konkrétní technologická omezení

**Protokoly nelze inspektovat:** ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**E2E šifrované messengery:**
- Signal, WhatsApp (personal), Telegram secret chats ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))
- **Důvod:** End-to-end encryption, FortiGate není v communication path ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Proprietární tunely:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Custom VPN protocols třetích stran
- Peer-to-peer encrypted transfers

**Cloud limitations:** ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- **Cloud service API changes** mohou způsobit broken file name logging ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))
- **Blind spot:** Direct mobile → cloud traffic mimo network ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- **Personal cloud accounts** (non-corporate) nelze kontrolovat ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Dokumentované slepé body:** ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/)) ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/))

| Typ provozu | FortiGate DLP | Důvod | Workaround |
|-------------|---------------|-------|------------|
| Signal/WhatsApp | ❌ | E2E encryption ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) | Není řešení |
| Personal VPN | ❌ | Tunely 3rd party ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) | App Control blocking ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) |
| Mobile → Cloud | ❌ | Mimo síť ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) | FortiDLP agent ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)) |
| Cloud-to-cloud | ❌ | Mimo perimetr ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) | FortiCASB ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) |
| Personal Dropbox | ❌ | Nekorporátní účet ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) | Shadow IT detection ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) |
| SFTP v flow mode | ❌ | Proxy required ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention)) | Switch to proxy |
| Password ZIP | ⚠️ | Obsah skrytý ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/)) | Block nebo Pass |
| Files >10MB | ⚠️ | Default limit ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I)) | Zvýšit limit |

### 7.2 Blind spots při E2E šifrování

**Fundamentální limity:** ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Traffic mimo perimetr:**
- Endpoint → cloud direct (4G/5G, public WiFi) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Roaming laptop mimo VPN ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Workaround strategie:** ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Endpoint DLP:**
- FortiDLP agent na všech zařízeních ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Monitoring i offline a mimo síť ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**ZTNA místo VPN:** ([https://www.fortinet.com/products/endpoint-security/forticlient](https://www.fortinet.com/products/endpoint-security/forticlient))
- Universal ZTNA pro granular per-session kontrolu
- Continuous posture check

**Application Control:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Blokování neautorizovaných VPN apps
- Blokování anonymizačních služeb (Tor, proxies)

### 7.3 Realita cloud/SaaS kontroly

**Co funguje:** ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))

**API-based monitoring (FortiCASB/FortiDLP):**
- Microsoft 365: OneDrive, SharePoint, Teams ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/362247/microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector](https://docs.fortinet.com/document/fortidlp/1.0.0/fortidlp-administration-guide/412342/enabling-the-microsoft-sharepoint-and-onedrive-connector)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- Google Drive, Salesforce, Dropbox, Box ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- **Výhoda:** Sleduje všechny uživatele bez ohledu na lokaci ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf))

**Co nefunguje/je obtížné:** ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Personal accounts:**
- Dropbox personal, Google Drive personal – **nelze kontrolovat** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Projectplace, Slack, Zoom file sharing – **limited visibility** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Shadow IT:**
- FortiCASB dokáže detekovat (inventory) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf](https://fortifirewall.com.br/config/imagens_conteudo/categorias/pdfs/FortiCASB.pdf))
- **Blokování vyžaduje** network-level enforcement (FortiGate Application Control) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**CRM SaaS (Salesforce):**
- API-based monitoring funguje ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- **Inline DLP nefunguje** bez CASB ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))

### 7.4 False positive/negative rate

**FortiGate DLP:**
- ❌ **N/A** – vendor nepublikuje specifickou FP/FN rate ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives)) ([https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives))
- Community reports: varies by policy complexity ([https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/](https://www.reddit.com/r/fortinet/comments/1467z2r/fortigate_dlp/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Dokumenty odhadují **10-20% FP v cloudu** ([Based on analysis across documents, estimated range](Based on analysis across documents, estimated range))

**FortiNDR (related product):** ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives)) ([https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/%20fortigate/7.0.5/administration-guide/441436/working-with-false-positives-and-false-negatives))
- False positive example: 0.25% (5 FP z 2000 souborů) ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives))
- **Best practice:** submission to FortiGuard při FP ([https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives](https://docs.fortinet.com/document/fortindr/7.6.0/administration-guide/441436/working-with-false-positives-and-false-negatives))

**Forcepoint DLP benchmark:** ([https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf](https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf))
- Recall level target: **70%** (true positives / [TP+FN]) ([https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf](https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf))
- Machine learning accuracy závisí na kvalitě training data ([https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf](https://help.forcepoint.com/dlp/10/machine_learning/machine_learning.pdf))

**Faktory zvyšující FP/FN:** ([https://www.cyberhaven.com/infosec-essentials/what-are-false-positives](https://www.cyberhaven.com/infosec-essentials/what-are-false-positives)) ([https://www.avfirewalls.com/FortiDLP.asp](https://www.avfirewalls.com/FortiDLP.asp))

**False Positives:** ([https://www.cyberhaven.com/infosec-essentials/what-are-false-positives](https://www.cyberhaven.com/infosec-essentials/what-are-false-positives))
- Přílišné restrictive policies
- Nedostatečné whitelisting legitimního provozu
- Cloud service API changes (false file name detection) ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/153498/data-loss-prevention))

**False Negatives:** ([https://www.avfirewalls.com/FortiDLP.asp](https://www.avfirewalls.com/FortiDLP.asp)) ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/))
- Soubory přesahující size limit (default 10 MB) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/201406/configuring-performance-optimization-options)) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))
- Obfuscated/encrypted data před exfiltrací ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Nepodporované protokoly/encodings ([https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention](https://docs.fortinet.com/document/fortiproxy/7.6.2/administration-guide/153498/data-loss-prevention))

**Mitigation strategie:** ([https://www.avfirewalls.com/FortiDLP.asp](https://www.avfirewalls.com/FortiDLP.asp)) ([https://www.cyberhaven.com/infosec-essentials/what-are-false-positives](https://www.cyberhaven.com/infosec-essentials/what-are-false-positives))

**Tuning:** ([https://www.cyberhaven.com/infosec-essentials/what-are-false-positives](https://www.cyberhaven.com/infosec-essentials/what-are-false-positives))
- Risk-based prioritization (ne všechny alerty stejně důležité)
- Iterativní policy refinement ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist))
- User behavior profiling (FortiDLP ML) ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Whitelisting:** ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist)) ([https://support.codaintelligence.com/hc/en-us/articles/360016817519-Fortinet-Fortigate-NGFW-Remediation-Guide-for-Fingerprint-Network-Security-Check](https://support.codaintelligence.com/hc/en-us/articles/360016817519-Fortinet-Fortigate-NGFW-Remediation-Guide-for-Fingerprint-Network-Security-Check))
- Trusted applications, URLs, IP ranges
- SSL inspection exceptions pro update services ([https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection](https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection))

### 7.5 Doporučená architektura

**Gartner/Forrester guidance:** ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp)) ([https://global.fortinet.com/lp-en-2022-forrester-wave](https://global.fortinet.com/lp-en-2022-forrester-wave)) ([https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html](https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html)) ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))

**Fortinet positioning:**
- **Leader** v 2025 Gartner Magic Quadrant for Hybrid Mesh Firewall ([https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html](https://finance.yahoo.com/news/fortinet-named-leader-2025-gartner-150300081.html)) ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall))
- **Leader** v 2024 Forrester Wave Enterprise Firewalls ([https://global.fortinet.com/lp-en-2022-forrester-wave](https://global.fortinet.com/lp-en-2022-forrester-wave)) ([https://www.fortinet.com/blog/business-and-technology/fortinet-named-leader-in-the-forrester-wave-enterprise-firewall-solutions-q4-2024-report](https://www.fortinet.com/blog/business-and-technology/fortinet-named-leader-in-the-forrester-wave-enterprise-firewall-solutions-q4-2024-report))
- ❌ **N/A** – není Leader v dedicated DLP Magic Quadrant (Gartner nepublikuje standalone DLP MQ v recent years)

**Gartner 2025 Strategic Assumption:** ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp))

> *"By 2027, 70% of CISOs in larger enterprises will adopt a consolidated approach to address both insider risk and data exfiltration use cases."*

> *"By 2027, organizations incorporating intent detection and real-time remediation will realize one-third reduction in data loss incidents."*

**Best practice architektury:** ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot)) ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist)) ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))

**Perimetrická DLP (FortiGate) vhodná pro:** ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities)) ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))
- On-prem datacenters
- Known network perimeter
- High-throughput inspekce
- IT/OT boundary v energetice ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))

**Endpoint DLP (FortiDLP) vhodný pro:** ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Remote/hybrid workforce
- BYOD scenarios ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Offline data protection ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- Critical workstations (engineering) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Cloud-native DLP (MS Purview) vhodný pro:** ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- Microsoft 365 heavy users ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- Tight Azure/Entra ID integration ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- Lower complexity for cloud-only orgs ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))

**Hybrid approach (DOPORUČENO pro energetiku):** ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot)) ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
1. **FortiGate** na perimetru OT/IT segmentu ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
2. **FortiDLP** na kritických workstations (engineering) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
3. **FortiCASB** pro cloud/SaaS monitoring ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
4. **FortiSIEM** + **FortiAnalyzer** pro centralizovaný monitoring ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977)) ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp))

**Layered defense architektura:** ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp)) ([https://www.endpointprotector.com/blog/nist-800-171-compliance-and-data-loss-prevention-2/](https://www.endpointprotector.com/blog/nist-800-171-compliance-and-data-loss-prevention-2/))

```
1. Network Perimeter → FortiGate DLP (email, web, FTP)
2. Endpoints → FortiDLP (USB, offline, data-at-rest)
3. Cloud/SaaS → Microsoft Purview nebo CASB (M365, native apps)
4. SIEM Integration → FortiSIEM/třetí strana (correlation, compliance)
```

### 7.6 POC checklist a doporučení

**PoC struktura (12-week recommended):** ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist)) ([https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection](https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection)) ([https://www.plasmaticsun.com/blog/fortigate-best-practices-baseline](https://www.plasmaticsun.com/blog/fortigate-best-practices-baseline))

**Fáze 1: Discovery (2-4 weeks)** – Log-only mód, collect baseline, analyze false positives, document exceptions

**Fáze 2: Tuning (2-4 weeks)** – Adjust confidence levels (High/Medium/Low) ([https://docs.fortinet.com/document/fortigate/7.6.2/administration-guide/559168/assign-confidence-levels-in-fortiguard-managed-dlp-dictionaries](https://docs.fortinet.com/document/fortigate/7.6.2/administration-guide/559168/assign-confidence-levels-in-fortiguard-managed-dlp-dictionaries)), create custom dictionaries, reduce FP to <5%

**Fáze 3: Pilot (2-4 weeks)** – Enable blocking pro specific departments, monitor helpdesk tickets

**Fáze 4: Production (4+ weeks)** – Gradual enterprise rollout, continuous optimization

**Co testovat v pilotním provozu:** ([https://www.plasmaticsun.com/blog/fortigate-best-practices-baseline](https://www.plasmaticsun.com/blog/fortigate-best-practices-baseline)) ([https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection](https://docs.fortinet.com/document/fortigate/7.4.0/best-practices/598577/ssl-tls-deep-inspection)) ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist))

**Functionality testing:** ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist))
1. **SSL Inspection impact:**
   - Baseline throughput bez SSL inspection
   - Throughput s deep SSL inspection + DLP
   - User experience (latence web browsing, email)

2. **DLP accuracy:**
   - False positive rate na reálném provozu (min. 1-2 týdny)
   - False negative testing (intentional data leak simulation)
   - Custom pattern effectiveness (české RČ, IČO)

3. **Protocol coverage:**
   - HTTPS (webmail, cloud storage)
   - SMTP/SMTPS (email exfiltration)
   - SFTP/SCP (admin/engineer workflows)
   - Cloud apps (OneDrive, SharePoint – requires FortiCASB/FortiDLP)

4. **Performance limits:**
   - Maximum file size handling
   - Concurrent session limit testing
   - HA failover s aktivní DLP inspkcí

5. **Operational overhead:**
   - Čas na vytvoření custom policy
   - Čas na tuning (FP reduction)
   - Forensic investigation workflow

**Cloud/SaaS specific:** ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))
- PoC FortiCASB API connector pro OneDrive/SharePoint
- Testovat latenci API-based monitoring
- Ověřit data sovereignty (CASB region selection)

**Integration testing:** ([https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf](https://www.fortinet.com/content/dam/fortinet/assets/alliances/Fortinet-Splunk-Deployment-Guide.pdf)) ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977))
- Syslog export do SIEM (Splunk/QRadar/Sentinel)
- FortiAnalyzer DLP reporting ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention))
- AD/LDAP user mapping ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/327890/deploying-the-security-fabric))

**Failure scenarios:** ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/)) ([https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/](https://www.reddit.com/r/fortinet/comments/1m1bq6w/best_way_to_configure_fortigate_hafailover/))
- HA failover s aktivním DLP provozem ([https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/](https://www.samuraj-cz.com/en/article/fortigate-high-availability-cluster-and-virtual-domains-vdom/))
- Network outage – endpoint DLP funguje offline? ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- FortiAnalyzer disk full – co se stane s archival? ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp))

**Identification slabých míst:** ([https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/](https://www.catonetworks.com/blog/how-cato-is-transforming-encrypted-traffic-security/)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Blind spot testing:**
- Mobile device → cloud direct (mimo VPN) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- Personal VPN použití zaměstnanci ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))
- E2E encrypted messengers (WhatsApp) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/))

**Bypass techniques:** ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) ([https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/](https://securityfocal.com/data-loss-prevention-dlp-limitations-and-how-to-bypass/))
- Encrypted ZIP files
- Steganography
- Data chunking (malé soubory pod limit) ([https://www.youtube.com/watch?v=MhqIPKmZX4I](https://www.youtube.com/watch?v=MhqIPKmZX4I))

**Testing resources:**
- DLPTest.com poskytuje free HTTP/HTTPS POST testing, FTP a sample datasets ([https://dlptest.com/](https://dlptest.com/))
- FortiGate Forum dokumentuje real-world SSN false positive case s improved regex ([https://forum.fortinet.com/tm.aspx?m=54751](https://forum.fortinet.com/tm.aspx?m=54751))

**Success kritéria POC:**
- ✅ Detection accuracy >95%
- ✅ False positive rate <5%
- ✅ Performance impact <20% throughput reduction
- ✅ User satisfaction <10 helpdesk tickets per 1000 users/month

**Public case studies/RFP templates:**
- ❌ **N/A** – Fortinet nepublikuje veřejné DLP RFP templates ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist)) ([https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf](https://www.fortinet.com/content/dam/fortinet/assets/ebook/eb-sase-customer-stories.pdf))
- Fortinet **DLP Security Checklist** dostupný online ([https://www.fortinet.com/uk/resources/articles/dlp-security-checklist](https://www.fortinet.com/uk/resources/articles/dlp-security-checklist))

**Best practice quote:** ([https://purplesec.us/learn/data-loss-prevention/](https://purplesec.us/learn/data-loss-prevention/))

> *"Do not boil the ocean right out of the gate. Go for small wins instead of turning on every policy checkbox. Start with small subset, demonstrate value to leadership, gradually build over time."*

**Sizing kritéria:** ([https://balanced.plus/how-to-properly-size-a-fortigate-for-optimal-performance/](https://balanced.plus/how-to-properly-size-a-fortigate-for-optimal-performance/)) ([https://www.corporatearmor.com/wp-content/uploads/2020/10/How_to_Guide_FortiGate_Sizing_Guide_Corporate_Armor.pdf](https://www.corporatearmor.com/wp-content/uploads/2020/10/How_to_Guide_FortiGate_Sizing_Guide_Corporate_Armor.pdf))
- Zaměřit se na **Threat Protection a SSL Inspection throughput**, ne basic firewall specs
- Počítat servery jako +10 users
- Zahrnout BYOD a IoT
- Plánovat 20-30% růst kapacity over 3-5 let ([https://balanced.plus/how-to-properly-size-a-fortigate-for-optimal-performance/](https://balanced.plus/how-to-properly-size-a-fortigate-for-optimal-performance/))

**Proxy mód VDOM workaround:** ([http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html](http://myitmicroblog.blogspot.com/2018/10/data-leak-prevention-dlp-on-fortigate.html))
- Vytvoření separátního VDOM v proxy módu výhradně pro DLP
- Hlavní VDOM ponechat ve flow módu pro ASIC acceleration
- Minimalizuje performance impact při zachování DLP capabilities

---

## 8. Porovnání s konkurencí

### 8.1 Microsoft Purview DLP

**Silné stránky:** ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention)) ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Native Microsoft 365 integration** – seamless SharePoint, Teams, OneDrive ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Nižší complexity** pro organizace již v Microsoft ekosystému ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Lepší endpoint DLP** pro Windows (integrated s Defender) ([https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Cloud-first design** – optimalizováno pro SaaS ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **AI classification** – trainable classifiers ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention)) ([https://learn.microsoft.com/en-us/purview/information-protection-client](https://learn.microsoft.com/en-us/purview/information-protection-client))

**Slabé stránky:** ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Vendor lock-in** do Microsoft ekosystému ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Dražší** pro non-Office 365 použití ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Slabší network DLP** – vyžaduje separate network solutions ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **"Limited functionality and flexibility vs industry-leading DLP"** (user reviews) ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024))
- **"UI not user-friendly", "poor integration even with other Microsoft DLP tools like Exchange Online"** ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention))

**Purview rating:** **4.1/5 stars** (30 reviews), 92% recommend ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention))

**Kdy vybrat Purview:** ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- Microsoft 365/Azure heavy users
- Cloud-first/cloud-only organizace
- Tight compliance s Microsoft Information Protection

### 8.2 Forcepoint DLP

**Silné stránky:** ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- **Comprehensive channels:** email, web, endpoint, network, cloud, mobile ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- **1700+ předpřipravených šablon** (150+ regionů, všechna odvětví) ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp)) ([https://www.nomios.com/news-blog/2021-gartner-magic-quadrant-network-firewalls/](https://www.nomios.com/news-blog/2021-gartner-magic-quadrant-network-firewalls/))
- **Advanced classification:** OCR, ML, fingerprinting ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- **Risk-Adaptive Protection (RAP)** – real-time policy adjustment based on user behavior ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp))
- **Single policy engine** napříč všemi kanály ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))

**Slabé stránky:** ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- **High complexity**, steep learning curve
- **Extensive tuning required** pro false positives
- **Complex pricing**, expensive pro SMB

**Forcepoint rating:** **4.4/5 stars** (528 reviews), 90% recommend ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention))

**Kdy vybrat Forcepoint:** ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- Dedicated DLP primary requirement
- Advanced ML-based behavioral analytics needed
- Multi-channel unified policy management
- Regulated industries (finance, healthcare)

### 8.3 Symantec DLP

**Silné stránky:** ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention)) ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))
- **Enterprise-grade legacy leader** s komplexní endpoint, network, storage a cloud podporou ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))
- Pre-built GDPR, HIPAA, PCI-DSS, SOX templates ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))
- **Advanced features:** EDM, Indexed Document Matching, Vector ML ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))
- Global scalability pro multinationals

**Slabé stránky:** ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))
- **High complexity**, vyžaduje expertizu
- **Broadcom acquisition uncertainty** (support, roadmap)
- **Expensive enterprise licensing**
- **Legacy architektura** vs cloud-native konkurence

**Symantec rating:** **4.5/5 stars** (350 reviews) ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention))

### 8.4 Kdy který řešení

**FortiGate DLP doporučeno pro:** ([https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall](https://www.fortinet.com/corporate/about-us/newsroom/press-releases/2025/fortinet-named-a-leader-in-the-2025-gartner-magic-quadrant-for-hybrid-mesh-firewall)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Organizace již s Fortinet Security Fabric
- On-prem datacentery s high-throughput requirements ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- Network perimeter DLP primary use case ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))
- TCO-sensitive projekty ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf))

**Microsoft Purview doporučeno pro:** ([https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024](https://www.nightfall.ai/blog/microsoft-purview-alternatives-for-data-security-and-data-loss-prevention-in-2024)) ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- Microsoft 365/Azure heavy users
- Cloud-first/cloud-only organizace
- Tight compliance s Microsoft Information Protection

**Forcepoint doporučeno pro:** ([https://www.forcepoint.com/blog/insights/best-dlp-software](https://www.forcepoint.com/blog/insights/best-dlp-software))
- Dedicated DLP primary requirement
- Advanced ML-based behavioral analytics needed
- Multi-channel unified policy management
- Regulated industries (finance, healthcare)

**Hybrid approach (Fortinet + Purview):** ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- FortiGate pro network perimeter DLP ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/))
- Microsoft Purview pro Office 365/SharePoint ([https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/](https://www.selecthub.com/data-loss-prevention-software/forcepoint-dlp-vs-purview-dlp/))
- FortiDLP pro endpoint DLP mimo Microsoft ekosystém ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))

**Srovnávací tabulka:**

| Aspekt | FortiGate DLP | Microsoft Purview | Forcepoint | Symantec |
|--------|---------------|-------------------|------------|----------|
| Network DLP | **Silný** | Slabý | Silný | Silný |
| Endpoint DLP | ❌ Ne (FortiDLP sep.) | Střední | **Silný** | **Silný** |
| Cloud/SaaS | Slabý | **Silný (M365)** | Silný | Silný |
| Data Discovery | ❌ Ne | Střední | **Silný** | **Silný** |
| Deployment Ease | Střední | **Snadný** | Obtížný | Obtížný |
| SMB Cost | **Dobrý** | **Výborný** | Vysoký | Vysoký |
| TCO | **$2/Mbps** ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf)) | E5 $57/user/m ([https://www.peerspot.com/products/comparisons/forcepoint-data-loss-prevention_vs_microsoft-purview-data-loss-prevention](https://www.peerspot.com/products/comparisons/forcepoint-data-loss-prevention_vs_microsoft-purview-data-loss-prevention)) | High | High |
| Rating | N/A | 4.1/5 ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention)) | 4.4/5 ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/forcepoint-dlp-vs-microsoft-purview-data-loss-prevention)) | 4.5/5 ([https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention](https://www.gartner.com/reviews/market/data-loss-prevention/compare/product/fortidlp-vs-symantec-data-loss-prevention)) |
| Templates | 500+ ([https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service](https://docs.fortinet.com/document/fortigate/7.6.4/administration-guide/287510/fortiguard-dlp-service)) | Built-in | 1700+ ([https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp](https://www.forcepoint.com/blog/insights/2025-gartner-market-guide-dlp)) | Extensive |
| Best For | Fortinet shops | M365 users | Enterprise DLP | Large corps |

---

## Závěr a doporučení

FortiGate DLP nabízí **konkurenceschopné TCO ($2 per protected Mbps, nejnižší v odvětví)** ([https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf](https://www.fortinet.com/content/dam/fortinet/assets/analyst-reports/nss-labs-2018-ngfw-comparative-report-tco.pdf)) a solidní network perimeter ochranu, ale přichází s **architektonickými omezeními fundamentálními pro moderní hybrid enterprise**. Požadavek proxy módu s 36-62% performance degradací ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf)), nulová endpoint viditelnost bez dokoupení FortiDLP ([https://www.comparitech.com/net-admin/fortinet-dlp-review/](https://www.comparitech.com/net-admin/fortinet-dlp-review/)), absence české lokalizace ([https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support](https://docs.fortinet.com/document/fortigate/7.4.1/fortios-release-notes/655316/language-support)) ([https://docs.fortinet.com/product/fortigate/7.6](https://docs.fortinet.com/product/fortigate/7.6)) a kritické slepé místo v cloud/SaaS workflow ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)) vyžadují pečlivé posouzení fit-for-purpose.

**Pro české energetické společnosti a kritickou infrastrukturu** platí dodatečná rizika: žádné ověřitelné regionální reference ([Comprehensive web search performed, no results found](Comprehensive web search performed, no results found)), nutnost custom implementace českých datových vzorů ([https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention](https://www.fortinet.com/support/support-services/fortiguard-security-subscriptions/data-loss-prevention)) ([https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/](https://rowan.legal/en/new-cybersecurity-act-to-implement-nis2/)) a potenciální compliance mezery bez multi-product stacku (FortiGate + FortiDLP + FortiCASB + FortiSASE). NIS2 a GDPR framework support je dobrý ([https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot](https://www.fortinet.com/demand/gated/wp-sans-enabling-nis-compliance-with-fortinet-ot)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Data_Privacy_Practices.pdf)), ale **praktická realizace vyžaduje významné investice nad rámec základní FortiGate licence**.

**Klíčová otázka před investicí:** Kolik % vašich citlivých dat opouští organizaci kanály, které FortiGate nevidí? Pokud je odpověď >30%, samostatné FortiGate DLP deployment neposkytne dostatečnou ochranu.

**Doporučení:**

✅ **FortiGate DLP je vhodný pro:**
- Organizace již investované do Fortinet ekosystému
- Převážně on-premises workflow s kontrolovaným perimetrem
- Ochotou budovat layered defense napříč multiple produkty
- TCO-sensitive projekty

❌ **NENÍ vhodný samostatně pro:**
- Remote/hybrid workforce (50%+ vzdálených)
- Cloud-first organizace s heavy SaaS použitím
- Požadavek na best-of-breed DLP bez vendor lock-in
- Organizace bez rozpočtu na FortiDLP + FortiCASB

**Doporučená minimální architektura pro energetiku/KI:**

**Tier 1 (on-prem primary):**
- FortiGate s FortiGuard DLP Service na IT/OT boundary ([https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/](https://industrialcyber.co/news/fortinet-updates-its-ot-security-platform-for-critical-infrastructure-protection/)) ([https://www.fortinet.com/uk/solutions/industries/power-utilities](https://www.fortinet.com/uk/solutions/industries/power-utilities))
- FortiAnalyzer pro DLP archival a reporting ([https://www.avfirewalls.com/FortiAnalyzer-1000F.asp](https://www.avfirewalls.com/FortiAnalyzer-1000F.asp)) ([https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention](https://docs.fortinet.com/document/fortianalyzer/7.6.4/administration-guide/640898/data-loss-prevention))
- Custom Czech patterns (RČ, IČO, adresy) ([https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles](https://docs.fortinet.com/document/fortisase/25.3.47/feature-administration-guide/506700/configuring-dlp-dictionaries-sensors-and-profiles)) ([https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4](https://docs.fortinet.com/document/fortigate/7.4.0/new-features/480328/gui-support-for-exact-data-match-edm-for-data-loss-prevention-7-4-4))

**Tier 2 (hybrid workforce):**
- +FortiDLP Standard na critical workstations (engineering, executives) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- +FortiCASB API-based monitoring pro Office 365/cloud storage ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb))

**Tier 3 (comprehensive):**
- +FortiDLP Enterprise všichni zaměstnanci – ML-based insider risk ([https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/](https://securityboulevard.com/2024/11/fortinet-adds-data-loss-prevention-capability-following-acquistion-of-next-dlp/)) ([https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/fortidlp.pdf))
- +FortiSASE pro remote users – Universal ZTNA + cloud DLP ([https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf](https://www.tdsynnex.com/na/us/fortinet/wp-content/uploads/sites/88/2024/05/fortisase.pdf)) ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/244761/api-based-casb-monitoring))
- +FortiSIEM pro advanced correlation a automated response ([https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977](https://community.fortinet.com/t5/FortiGate/Technical-Tip-IBM-Qradar-as-Syslog-server-of-the-FortiGate/ta-p/344977))

**KRITICKÉ:** Fortinet DLP vyžaduje **multi-product přístup** pro plné pokrytí. Single FortiGate DLP **není dostatečný** pro moderní hybrid/cloud environment ([https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb](https://docs.fortinet.com/document/fortisase/latest/feature-administration-guide/690102/api-based-casb)) ([https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/](https://www.reddit.com/r/fortinet/comments/14pdxew/data_leak_prevention_but_how/)).

---
