# Executive Summary
<div align="justify"> 
In our increasingly interconnected world, it is crucial to understand the risk of an outbreak originating in humans or animals in one country/region and then spreading to the rest of the world (Goubar et al. 2009, Bogoch et al. 2014). We propose to develop a general automated framework that allows real-time mapping of the risk of exportation of an outbreak event from one country to another. Our visualization tool will, in accordance with the Global Health Security Agenda, strengthen the global capacity to prepare for and prevent the next pandemic.
</div>

# Problem Statement
<div align="justify"> 
Pandemics and emerging diseases cause catastrophic morbidity, mortality, and economic hardship and may occur at any time. Increasing globalization of commerce, finance, production, and services has fostered rapid global movement of people, animals, plants, food, and feed. With the transportation of people and goods comes the widespread dispersion of pathogens that cause infectious diseases and the vectors that may spread them. Outbreaks that begin in the most remote parts of the world now spread swiftly to urban centers in countries far away with dangerous, global consequences.
</div>
<div align="justify"> 
One example of this can be seen with the current yellow outbreak fever, the largest in Africa in 30 years. It began in late 2015 in Angola and, despite the existence of an effective vaccine, spread into neighboring DR Congo. Furthermore, due to international travel, it has also resulted in cases further abroad, such as in China. Thousands have been affected and hundreds have died. If yellow fever were to become established in Asia, where a large susceptible population resides and competent vector mosquitoes exist, it would represent a public health disaster of enormous proportions, in particular as an adequate supply of vaccine doesn’t exist (Wasserman et al. 2016).
Rapid recognition and response to potential pandemics and emerging diseases have become essential global health priorities, but public health efforts to expand and improve the collection of data and speed the sharing of information have fallen short. These have been further hindered by the failure of the economic and trade sectors to embrace the urgency of supporting a parallel globalization of public health. For example, the spread of Zika to the Americas was predicted and reported on by one of the subject matter experts at the Program on Monitoring Emerging Diseases (ProMED) long before the first cases actually occurred (Archive Number: 20140309.2322907, accessible at www.promedmail.org). Lacking an easy to use and openly accessible visualization of the risk, this information did not have the significant impact on public health resource allocation and decision making that might have curtailed this epidemic.
</div>

# Proposed Solution
<div align="justify">
 Early detection of infectious disease outbreaks has the potential to limit the size of an outbreak and prevent an outbreak from becoming a pandemic. Among the critical components of surveillance systems are broad sources of information, personnel trained in field epidemiology and digital disease detection, and regional and interdisciplinary networks to foster communication. Gathering reliable, accurate, and timely data, while critical, is just the first step in the disease surveillance process. Compiling the data, conducting analysis, and generating actionable reports that are easily understood are equally important. Only well informed decision makers can effectively react to infectious disease events, rapidly allocate human and financial resources, and marshal a coordinated response.
</div>
<div align="justify"> 
To address these issues, the International Society for Infectious Diseases (ISID) through its program ProMED along with project partners the Imperial College London, HealthMap, and HealthSites.io, propose to develop a user friendly tool to estimate and visualize the risk of international disease spread posed by outbreak events in real time. Developed for one pathogen with focus on one geographic region, the prototype will be designed to be rapidly scalable by extending it to a group of pathogens with similar transmissibility and, over time, to an increasing number of pathogens of significance to humans and animals on a global scale. We will use outbreak information reported by ProMED combined with multiple other data streams into a single methodological framework. In a given location, the risk of disease spread from a local or distant source depends on a number of factors: 1) the initial number of cases, 2) the transmissibility of the pathogen, 3) the connectivity between areas, 4) the susceptibility of the populations at risk, and 5) the quality of the local health systems. Multiple free and openly accessible data sources exist that can provide information to quantify these drivers; the tool we propose to build will integrate several of these resources (data streams) to quantify spatial heterogeneity in the risk of disease spread and provide, for a given country, an assessment of where this risk comes from (Figure 1).
</div>
<div align="justify"> 

![schematic](https://cloud.githubusercontent.com/assets/13199244/23755167/6112e276-04d7-11e7-87be-5558c075361f.png)
</div>

<div align="center"> 
**Figure 1:** Schematic overview of the proposed tool including data streams 1 to 5.
</div>

# Data sources and modelling
<div align="justify"> 
ProMED has been operating for more than 20 years and the ProMED archives contain more than 70,000 records on outbreaks spanning 1994 to 2016 (www.promedmail.org). ProMED reports will be curated to retrieve information on selected previous outbreaks of international concern including case numbers ($I_{t}^{i}$ denoting the number of cases reported at time $$t$$ in country $i$), mortality, morbidity, and spread for use in the proposed system. 
</div>
<div align="justify"> 
Transmissibility of a pathogen can be quantified by the basic reproduction number, $R_0$, defined as the average number of secondary cases infected by a single case introduced in a large population with no immunity (Dieckmann, 2000). For most pathogens, $R_0$ is well characterized in the literature. We will perform a series of literature reviews to collect R0 estimates for the selected pathogen and, if appropriate, different contexts (e.g., seasonality). 
Connectivity between two countries can be approximated using different methods, from simple distance-based gravity models (Riley et al. 2015), to more complex approaches, e.g., using international flight records (Colizza et al. 2006). Demographic data will be obtained from the United Nation Population Division (UNPD, www.un.org) and from LandScan (Dobson et al. 2000). Flight data will be accessed through EcoHealth Alliance’s FLIRT (http://flirt.eha.io), a network analysis tool that enables detailed examination of flight networks (Huff et al. 2016). We denote $p_{i,j}$ the probability for individuals from country $j$ to be in contact with individuals from country $i$.
</div>
<div align="justify"> 
Susceptibility of the population in country $i$, $s_i$, will depend on both host and environmental factors. Host factors typically include prior immunity, acquired either naturally or through vaccination. We will rely on immunity levels recorded in the national assessments collated through the Global Health and Security Agenda (GHSA, ghsagenda.org). Environmental factors, such as temperature or humidity, may also play a role; if selected for inclusion in the model, these data will be obtained from Imperial College colleagues with extensive experience working with environmental factors (Garske et al. 2013). 
</div>
<div align="justify"> 
Finally, the quality of the health system in country $i$, $q_i$, will be informed from the GHSA assessment scores (where available) and data from Healthsites.io. Health facility information will include basic information such as number of facilities, type, and precise location. We will also collect and incorporate additional indicators of capacity and readiness such as number of staff, bed capacity, and other services available. Jointly, this will allow us to quantify the capacity of a health system of county i to prevent, detect, and respond to an outbreak. Additionally, the quality of the health system in the source country $j$ will influence the reporting rate, $r_j$, of cases in that country. The model will adjust the number of reported cases ($I_{t}^{i}$) accordingly.
In summary, the expected number of cases at time $t$ in country $i$ infected from source country $j$ will be modelled as:
</div>
<div align="center"> 
$I_{t}^{j,i}={{R}_{0}}\,f\left( I_{0,...,t-1}^{j},{{r}_{j}} \right)\,{{p}_{i,j}}\,{{s}_{i}}\,{{q}_{i}}$
</div>
<div align="justify"> 
where f describes how cases in the past influence the current risk of transmission, e.g., using the renewal equation (Cori et al. 2013), accounting for underreporting. By summing over all possible countries $j$, we will predict the overall number of cases expected in country $i$ at time $t$ as: 
</div>
<div align="center"> 
$I_{t}^{i}=\sum\limits_{j}{I_{t}^{j,i}}$
</div>
<div align="justify"> 
Since some of the drivers will be quantified as scores on a nominal scale (e.g., the quality of the health system), the expected number of cases will be interpreted as scores of relative risk. Finally, for each country $i$, the relative importance of each potential source country $j$ will be computed as ${I_{t}^{j,i}}/{I_{t}^{i}}\;$.
</div>

# Uncertainty and validation
<div align="justify"> 
The model parameters describing the drivers of disease spread (1 to 5 in Fig. 1) are all subject to uncertainties. For example, the estimates of the basic reproduction number for a pathogen retrieved from the literature may cover a range of plausible values. Aside from such parametric uncertainties, additional structural uncertainties stem from the choice of model used, e.g., to describe connectivity or environmental susceptibility.
</div>
<div align="justify"> 
Parametric uncertainties will be explored by numerically sampling from all plausible combinations of parameter values. This will lead to a full distribution of predicted risk, which will be summarized and reported as a central trend and two extreme predictions.
</div>
<div align="justify"> 
To account for structural uncertainties, a range of model structures will be considered, informed by the natural history of the pathogen and driven by data availability. In a validation phase, historical data will be used to train the model by comparing observed and predicted trends of disease spread in an Approximate Bayesian Computation (ABC) framework. Among all model structures and plausible sets of parameters, only those consistent with historical observations will be retained. Therefore, the validation phase will further allow us to integrate both parametric and structural uncertainties.
</div>

# Generalization
<div align="justify"> 
Once the tool has been fully developed and tested on the selected pathogen and geographic region, the system can be scaled by extending it to an increasing number of pathogens of significance to humans and animals on a global scale and regularly revised when new data becomes available. To foster scale up, the tool will be designed in a modular, flexible manner with emphasis on unit testing to ensure robustness and sustainability over time. The model will be developed in the open-source statistical software R and code will be made publically available via github.com to promote collaborative contributions.
</div>
<div align="justify"> 
HealthMap.org is a leading global disease monitoring and information dissemination system with significant previous experience in digital disease detection and mapping. Building on HealthMap’s expertise, we will develop a real-time web-based delivery platform for the risk of international disease spread. Projection and risk model outputs will be integrated to create interactive visualizations embedded in the ProMED website, with the capability of being disseminated elsewhere. The visualizations will have both spatial and temporal components, providing the user with the ability to look ahead over multiple time frames (next week, next month, etc.). Risk estimates will be displayed in the form of a heat map, with a corresponding color schema to indicate risk of disease outbreaks or spread, as well as a color schema to display uncertainty, in particular as time increases away from the present. Other visualizations can include epi curves at multiple scales (local, national, international) and disease vector or reservoir distribution. The visualization platform will be architected in php, R, and Illustrator, and the base map will be created and updated using the GoogleMaps API. All components will be built and maintained by the HealthMap team, but hosted on the ProMED website. The ultimate goal of the visualizations will be to provide the user with not only static information on the immediate risk of infectious disease spread, but also to provide multiple ‘what if’ scenarios.
</div>
<div align="justify"> 
ProMED subject matter experts will work closely with the modeling team by providing input on variables to add for specific disease threats. ProMED currently employs 45 subject matter experts (Moderators and Editors) distributed in 37 countries. These are individuals with at least doctoral level training whose expertise includes microbiology (parasitology, bacteriology, virology), epidemiology, vaccines, human and animal health, entomology, toxicology, plant pathology, as well as ecological and environmental health. Many also have regional emerging infectious disease expertise and therefore are highly knowledgeable regarding the threats in a particular area of the globe.
Cognizant that new outbreaks may at times present uncertainty regarding some aspects of the model, e.g., transmissibility or mortality, this uncertainty will be clearly communicated to the user. The system will be updated in real time to provide accurate risk assessments as relevant, reliable data emerges.
</div>

# Target end-users
<div align="justify"> 
Our proposed framework provides an easy to use tool that clearly communicates risks of disease importation in real-time. It will inform public health experts, health care workers, and the public of the risks of an outbreak spreading, and will aid government and non-governmental decision makers globally in allocating resources and preparing for the possible importation of an infectious disease threat to their country or region. An interactive tool hosted on the ProMED website, its use will require no knowledge of the underlying statistical software R; anyone with access to the Internet will be able to use it easily. We will seek end-user input at the initial stage of the proposed project to provide input on how to prioritize the pathogen(s) and associated disease(s), the geographical region(s), and the factors of spread that need to be accounted for. We will seek user feedback throughout the project to ensure a user friendly, intuitive web interface and design of the visualization tool. At the end of the project, we will present the tool to the end-users as well as other public health experts and decision makers at governmental and non-governmental organizations.  
</div>

# Training, maintenance, and other recurring requirements
<div align="justify"> 
As noted above, the use of the proposed information resource will have an intuitive user interface that will not require any training. Hosted on the ProMED website, it will require typical IT maintenance and software updates. 
</div>
<div align="justify"> Similar maintenance is already being performed by HealthMap and ProMED, and will continue beyond the project duration.
</div> 

# Advantages relative to existing solutions
<div align="justify"> 
Global health data, modelling frameworks, and visualization tools to analyze and visualize the spread of infectious diseases all exist but have not, to our knowledge, been brought together in a platform that automatically links all these aspects to generate risk maps based on reported outbreaks in real time.
</div>
<div align="justify"> 
From a modelling perspective, the approach we propose is inspired from a number of studies which have estimated the risk of disease spread from country to country in the context of specific diseases or specific outbreaks (Bogoch et al. 2014; Cauchemez et al. 2014; Fraser et al. 2009; Goubar et al. 2009; Huff et al. 2016; Poletto et al. 2014). Importantly, our tool proposes to quantify how the risk of disease importation is mitigated by local susceptibility as well as the quality of the local health systems, an element which has not, to our knowledge, been incorporated in previous studies. In this context, the contribution of healthsites.io to this project will be crucial, as it will allow us to incorporate in the model the latest available data on the number and capacity of health care facilities in select countries.
</div>
<div align="justify"> 
Many existing health facility data sources are either incomplete or lack open access. National governments many times have out of date information; humanitarian organizations are sometimes missing data on service availability. Restricted datasets do not enable coordination or cost efficiencies, and incomplete data do not enable an accurate analysis. Healthsites.io takes an open approach to creating a complete global health facility data set, creating tools and methods to integrate health service providers, governments, and volunteers into the process to foster a multi-source collection of health facility information.
</div>
<div align="justify"> 
Another key novelty of our methodology will be the ability to rapidly scale by extending it to other pathogens of international concern and its applicability to a range of circumstances, including outbreaks of emerging infectious diseases for which transmissibility might not be characterized in the literature, but could be rapidly estimated using tools our team has already developed (see Cori et al. 2013). Adopting such a general approach will be feasible thanks to the expertise of ProMED in curating and collecting data on any infectious disease.
</div>
<div align="justify"> 
Embedding our method within a generic tool that is ready in advance of the next outbreak will also allow us to estimate the risk of disease exportation/importation more promptly than in any previous study, when specific methods were developed during the outbreak. Making the estimates available online in real-time through easy-to-interpret visuals will also ensure the information is disseminated in a timely manner. This will be an improvement to the common current method where one-off estimates of risk are published in scientific papers and subject to potentially substantial publication delays.
</div>

# Current stage of development of the solution
<div align="justify"> 
Although the model has not yet been fully written and coded, we have a very clear plan as to what the elements of the model will be and how they will relate to data (Figure 1). Most sections of the model will be largely inspired from existing methodology developed for specific outbreaks, as outlined above, with which the Imperial College team is already very familiar. ProMED’s ability to collate data from experts around the world and to call on volunteer rapporteurs is long established, as is its connection to HealthMap visualizations. While project partners will seek to add additional data sources to improve the efficacy of the model, the data required for the model as currently envisioned is already accessible from publicly available sources including HealthSites, FLIRT, UNHCR, and GHSA.
</div>

# Impact
<div align="justify"> 
The earlier the risk of an outbreak can be identified, the earlier control measures can be deployed. Studies of epidemics, including during the West African Ebola outbreak, have shown that earlier implementation of control measures can dramatically reduce case numbers (Kurchaski et al. 2015). A system based on reliable data that communicates in real-time the risk of an outbreak occurring somewhere in the world and spreading to other countries or regions is urgently warranted. Offering user-friendly, real-time assessment of potential risk, our proposed tool will be a valuable information resource for decision makers as they allocate scarce human and financial assets. However, sometimes an outbreak in a given part of the world is not necessarily a threat to all other regions. During the West African Ebola outbreak, the risk perceived by Western countries was sometimes disproportionate compared to the actual risk these countries were likely to experience (Merino 2014). Having a simple tool, such as the one we propose, would allow policy makers and individuals, experts and novices, to easily obtain a scientifically robust, real-time estimate of their country’s risk. Access to such information would help avoid ‘epidemics of fear and stigma’ which can be detrimental to the control of the outbreak (Person et al. 2004).
</div>
<div align="justify"> 
Finally, our proposed tool could also have an economic impact as it would inform decision makers in allocating prevention and control resources tailored to the level of risk experienced by a country. For example, it would support the assessment of the need to increase disease detection and surveillance efforts in countries at high risk for disease importation and provide valuable information for determining the need to suspend air travel.
</div>

# Implementation plan
<div align="justify"> 
The 1½ year project will be split into three work-packages (Figure 2): WP-1 data collection and collation, WP-2 modelling and visualization, and WP-3 dissemination, integration of user feedback and capacity building.
WP-1 will be led by ProMED and healthsites.io and will provide the necessary data to inform the model. 
WP-2 will be mainly led by Imperial College and HealthMap and will focus on gradually developing the model as the data from WP-1 becomes available, as well as developing the visualization tool and user-friendly interface.
WP-3 will involve engaging with end-users, ensuring close collaborations and capacity building between the partners involved, and promoting the tool to both fellow researchers, public health agencies and other stakeholders. In particular, we will plan an initial consultation with end-users to refine the tool features, test the visualization tool and website integration with virtual user focus groups and then present the outcome at the end of the project. 
</div>

![fig2](https://cloud.githubusercontent.com/assets/13199244/23756171/b8b28448-04da-11e7-9849-4df26ed292c1.jpg)
<div align="center"> 
**Figure 2:** Timeline of the project.
</div>

# Sustainability
</div>
<div align="justify"> 
Once developed, tested, and automated, the system will be ready to scale to include other pathogens of international concern and expand to other regions of the world. Data on new, emerging disease threats and variables can then be added in real-time by ProMED staff located in Brookline, MA and ProMED’s 45 subject matter experts around the globe as new outbreaks evolve. HealthMap currently provides regular maintenance to its own website and the collaborative sections of the ProMED website. The HealthMap team will ensure that the visualization platform is regularly maintained without significant additional effort. Teams involved in this project are committed to making data generated through this system available open access – as ProMED has successfully done with its outbreak reporting data for more than 20 years.
</div>

# Team capacity and partnerships:

**ProMED / International Society for Infectious Diseases (ISID)**
Britta Lassmann, Maja Carrion, Larry Madoff
<div align="justify"> 
ProMED and ISID will lead the proposed project, manage administrative, and financial aspects, and provide ProMED data, data collation, and subject matter input through 57 staff including clinicians, veterinarians, microbiologists, virologists, epidemiologists, entomologists, and environmental health specialists located in 37 countries. 
</div>

**Imperial College London (Department of Infectious Disease Epidemiology)**
Anne Cori, Pierre Nouvellet
<div align="justify"> 
Imperial College will bring their infectious disease modelling and statistical expertise; they will develop the modelling framework
</div>

**HealthMap, Boston Children's Hospital (Harvard Medical School)**
Emily Cohn, John Brownstein
<div align="justify"> 
HealthMap will provide integration and visualization of the proposed framework into the ProMED platform
</div>

**Healthsites.io**
Nate Smith, Mark Herringer
<div align="justify"> 
Healthsites.io will provide health system data integration and the tools and data for tracking and updating accurate health facility information.
</div>

# Institutional Capacity
<div align="justify"> 
**The International Society for Infectious Diseases (ISID, www.isid.org)** is a nonprofit professional organization dedicated to supporting professionals from around the world, particularly those in low-resource countries, to prevent the spread of infectious diseases and investigate and manage infectious disease outbreaks when they occur. ISID supports a wide range of activities to develop the capacity of infectious disease practitioners in under-resourced regions.
</div>
<div align="justify"> 
ISID’s Program for Monitoring Emerging Diseases, ProMED (www.promedmail.org) was launched in 1994 to identify unusual health events related to emerging and reemerging infectious diseases and toxic events affecting humans, animals, wildlife, and plants. A groundbreaking venture into using non-traditional or informal information sources to generate reports of outbreaks, the efficacy of this approach has been demonstrated repeatedly (Chen et al, Brownstein et al, Hartley et al). The importance of strengthening global informal disease surveillance is now also recognized in the GHSA.
</div>
<div align="justify"> 
ProMED was the first organization to identify the early SARS activity in 2002, delivered the world’s first report on MERS in 2012, and gave early warnings of Zika spreading to the Americas in 2015. ProMED was also amongst the first to report on an undiagnosed hemorrhagic fever in Guinea in March 2014, foretelling the Ebola outbreak. ProMED-mail is noted for its ability to quickly detect and verify unusual health events around the world and share that information through posts that reach more than 80,000 subscribers in over 200 countries. ProMED is used by researchers, physicians, journalists, government officials, and quasi- and non-governmental organizations such as the World Health Organization, the Centers for Disease Control, and Médecins San Frontières.
</div>
<div align="justify"> 
ProMED is composed of one global network and seven regional networks that operate in multiple languages. Subject matter specialists (moderators) located in 37 countries use innovative surveillance methods to detect the earliest warning signs of an emerging infectious disease or toxic exposure event. ProMED reports data on outbreaks globally 24 hours a day, seven days a week, averaging eight outbreak reports per day. Rigorous reporting procedures, thorough review by health professionals, and minimal time delays represent its advantages. ProMED generates a large amount of information that will be most useful for risk assessments on a global level if associated with a quantitative evaluation of the importance of each event in relation to its potential for spread to other countries or regions.
ISID has a history of effectively administering large grants and successfully completing projects on time and on budget. Current work is funded by SGTF to develop innovative surveillance methodology education and establish the ProMED Middle East /North Africa and South Asia networks; CRDF Global to build ProMED presence in Iraq, Pakistan, and Yemen. Past projects to launch new ProMED activities were funded by the Nuclear Threat Initiative to establish the Russian-language service (ProMED-RUS) focusing on the region of the former Soviet Union; Google.org to establish ProMED-FRA, which reports in French on outbreaks in West Africa, and ProMED- EAFR, which provides English-language reports of importance to East Africa; and the Rockefeller Foundation to establish ProMED-MBDS (Mekong Basin Disease Surveillance). ProMED received support from the Bill and Melinda Gates Foundation for projects to support technology enhancements and to conduct research into vaccine confidence. ISID has received USG funding as subcontractor to other organizations for multiple projects including from USAID for the PREDICT and RESPOND initiatives and from DTRA for the BSV and GRITS projects.
</div>
<div align="justify"> 
ISID’s Program Director Britta Lassmann, MD is an Infectious Diseases physician with a longstanding interest in global health. She is a graduate of the Medical University of Vienna, Austria and has worked in Asia, Africa and Central America. She is board certified in Internal Medicine (Mayo Clinic) and Infectious Diseases (Yale University). Maja Carrion, MPH is the Assistant Director for ProMED. She holds a Master’s in Public Health from Boston University in International Health. For the past 10 years, she has led and managed public health projects and clinical research in Asia, Africa, South America, Europe, and the US. Her primary research interests are innovative infectious disease screening programs, disease and vector control, and neglected tropical diseases. Larry Madoff, MD, has served as Editor of ProMED since 2002 and has overall responsibility for its operation.  He is Professor of Medicine at the University of Massachusetts Medical School and an attending physician in its Division of Infectious Diseases and Immunology.  He is a graduate of Yale College and Tufts Medical School and performed his Internal Medicine residency at New York Hospital-Cornell. He completed his fellowship in infectious disease at Harvard Medical School and was a member of the faculty there until joining the University of Massachusetts in 2008. Dr. Marjorie Pollack, MD, is a consultant medical epidemiologist with over 30 years’ experience. After completing EIS training and a preventive medicine residency at CDC, she has worked in more than 50 countries around the world with agencies such as the WHO, PAHO, USAID, UNICEF, the World Bank, and the Asian Development Bank.
</div>

<div align="justify"> 
**The Department of Infectious Disease Epidemiology at Imperial College London (ICL)** has over a decade’s experience in statistical analysis of epidemic data. It hosts the MRC center for outbreak analysis and modelling, a center dedicated to the analysis of outbreak data, which works in close collaboration with policy makers. The research performed in the department is designed to better understand the transmission dynamics of infectious diseases in general. The department has been actively engaged in the response to the 2004 SARS outbreak, the 2009 influenza pandemic, the 2013-15 West African Ebola outbreak, as well as the recent MERS and Zika outbreaks, and draws on these experiences to develop tools to improve situational awareness and assist policy making during outbreaks.
Drs. Cori and Nouvellet are respectively research fellow and lecturer in the MRC center for outbreak analysis and modeling at ICL; they have worked on modelling a number of infectious diseases, and were both part of the MERS-CoV Scenario Modeling Working Group and of the WHO Ebola Response Team. Dr. Cori, applied mathematician by training, has developed several methods and software for the real-time analysis of outbreak data (Cori et al. 2013, Jombart et al. 2014 (1-2)) that have been used extensively during recent outbreaks, e.g. the West African Ebola Outbreak (WHOERT 2014, WHOERT 2015, Villabona-Arenas et al. 2016). Dr. Nouvellet is a quantitative ecologist by training; he has worked on human-to-human, vector-borne, and zoonotic diseases. Recently, he was involved in analyzing the epidemiology of Zika in South America, relying partly on one of the aforementioned tools (Ferguson et al. 2016). Together, they developed a forecasting tool in the context of the West African Ebola outbreak. The tool was used in a forecasting challenge organized by the Fogarty International Center, where it ranked amongst the best performing tools.
</div>

<div align="justify"> 
**HealthMap**, a team of researchers, epidemiologists, and software developers at Boston Children's Hospital (Harvard Medical School), is an established global leader in utilizing online informal sources for disease outbreak monitoring and real-time surveillance of emerging public health threats. HealthMap brings together disparate data sources, including online news aggregators, eyewitness reports, expert curated discussions, social media, and validated official reports to achieve a unified and comprehensive view of the current global state of infectious diseases and their effect on human and animal health. A longtime collaborator with ProMED on multiple projects, HealthMap provides innovative technology solutions for disease surveillance. Emily Cohn, MPH is a Project Manager for HealthMap. She holds a Master’s of Public Health from Boston University in Epidemiology. She has been with HealthMap for three years, managing innovative surveillance projects and research. John S. Brownstein, Ph.D., is a Professor of Pediatrics at Harvard Medical School and the Chief Innovation Officer of Boston Children’s Hospital. He has been at the forefront of the development and application of public health surveillance including HealthMap.org, an internet-based global infectious disease intelligence system.
</div>

<div align="justify"> 
**Healthsites.io, (the Global Healthsites Mapping Project),** is developing tools and methods to integrate health service providers, governments, and volunteers in order to build a multi-source collection of health facility information. Using volunteered geographic information collection processes and open source automatic data import processes, key objectives of the project are to enable users to discover what healthcare facilities exist, make the details of each location easily accessible, and provide data on the services and resources available at each site. Through collaborations with users, trusted partners, and OpenStreepMap, Healthsites captures and validates the location and contact details of health facilities and makes this data freely available under an Open Data License. Data is accessible over the Internet through an API and other formats such as GeoJSON, Shape files, KML, CSV.
</div>


# Risks: Potential challenges and risk mitigation strategy
<div align="justify"> 
ProMED and HealthMap have been successfully working collaboratively for many years, and all partners involved in the proposed project have long experience interacting with other research groups as well as public health agencies. While we expect this will be a smooth collaboration, we are cognizant of other potential risks. These include: Data collection can often take longer and be more challenging than expected. We expect this risk will be mitigated because our proposal relies mainly on low-risk data. Indeed, data stream 1 mainly consists of data which has already been collected (historical ProMED records). Current ProMED posts will flow into the proposed system in real-time using systems which have already been developed, tested, and deployed. Data stream 2 relies on literature reviews. Data streams 3 and 4 will use data which is already available online. Data stream 5 will also rely on data already available online, as well as data available through Healthsites.io that will be updated over time through their established protocol of combining national master facility lists with volunteered geographic information. In the case that national master facility lists are not available, we will make use of other humanitarian and health service provider data.
</div>
<div align="justify"> 
Where data on specific disease threats or variables is not available through publicly accessible sources, we will consult with ISID’s EpiCore membership comprised of more than 1,500 professionals (human and veterinary health and epidemiology) around the globe for input.
</div>
<div align="justify"> 
As most elements of the proposed methodology have already been used in more specific contexts, we do not foresee any major methodological issues. Data visualizations will take into consideration the degree of uncertainty associated with the modeling outputs. These considerations will be taken into account prior to data dissemination, to avoid unnecessary or undue concern. 
</div>
<div align="justify"> 
Our proposed implementation plan is designed to allow our tool to be developed, tested, and automated during the period of performance and then enhanced incrementally through the addition of supplemental data streams. During the duration of the proposed project, we will focus on a single pathogen and select region to develop, test, and automate the platform. This can then be expanded to more diseases of global concern over time. 
</div>
<div align="justify"> 
ProMED relies on the Internet for both communications among moderators, editors, and rapporteurs (regular volunteer information providers). The communications infrastructure in many of the countries we are proposing to work in is sub-optimal, particularly in rural areas. This presents a risk to the success of the proposed project. We feel this risk will be mitigated by the expected continued expansion of the mobile network operator infrastructure in Africa and elsewhere. Furthermore, ProMED has been able to successfully operate for decades despite this potential risk due to the dedication and commitment of its moderators and editors.
</div>
<div align="justify"> 
Many countries in which ProMED works have fragile government structures. This risk will be mitigated through the support and guidance of regional and national private sector infectious disease organizations. Similarly, where politically unstable environments hinder health system operations, ProMED’s past experience successfully engaging moderators and establishing networks in politically unstable countries including Iraq and Sudan will mitigate this risk, as will the support of regional and national private sector infectious disease organizations.
</div>

**References:**
* Goubar et al. An approach to estimate the number of SARS cases imported by international air travel. Epidemiol Infect 2009
* Bogoch et al. Assessment of the potential for international dissemination of Ebola virus via commercial air travel during the 2014 west African outbreak, Lancet 2014
* Wasserman et al. Yellow fever cases in Asia: primed for an epidemic, Int J Infect Dis 2016 
* Cauchemez et al. Local and regional spread of chikungunya fever in the Americas, Eurosurveillance 2014 
* Colizza et al. The role of the airline transportation network in the prediction and predictability of global epidemics, PNAS 2006
* Cori et al. A new framework and software to estimate time-varying reproduction numbers during epidemics, AJE 2013
* Diekmann and Heesterbeek. Mathematical epidemiology of infectious diseases: model building, analysis and interpretation. New York: Wiley. 2000 
* Dobson et al. LandScan: A Global Population Database for Estimating Populations at Risk, Photogrammetric Engineering & Remote Sensing 2000 
* Edmunds et al. The pre-vaccination epidemiology of measles, mumps and rubella in Europe: implications for modelling studies, Epidemiol Infect 2000  
* Fraser et al. Pandemic Potential of a Strain of Influenza A (H1N1): Early Findings, Science 2009  
* Ferguson et al. Countering Zika in Latin America, Science 2016  
* Garske et al. Estimating air temperature and its influence on malaria transmission across Africa, PLoS One 2013  
* Goubar et al. An approach to estimate the number of SARS cases imported by international air travel, Epidemiol Infect. 2009  
* Huff et al. FLIRT-ing with Zika: A Web Application to Predict the Movement of Infected Travelers Validated Against the Current Zika Virus Epidemic, PLOS Currents Outbreaks 2016  
* Jombart et al.  (1) Bayesian Reconstruction of Disease Outbreaks by Combining Epidemiologic and Genomic Data, PLoS Comp Biol 2014  
* Jombart et al.  (2) OubtreakTools, a new platform for disease outbreak analysis using the R software, Epidemics 2014  
* Kurchaski et al, Measuring the impact of Ebola control measures in Sierra Leone, PNAS 2015  
* Merino, Response to Ebola in the US: misinformation, fear, and new opportunities, BMJ 2014 
* Person et al. Fear and Stigma: The Epidemic within the SARS Outbreak, EID 2004  
* Chan et al, Global capacity for emerging infectious disease detection, Proc Natl Acad Sci USA, 2010  
* Brownstein et al, Influenza A (H1N1) Virus — Online Monitoring. The New England Journal of Medicine, 2009  
* Hartley et al, An overview of Internet biosurveillance. Clinical Microbiology and Infection, 2013  
* Poletto et al. Assessment of the Middle East Respiratory Syndrome coronavirus (MERS-COV) epidemic in the Middle East and risk of international spread using a novel maximum likelihood analysis approach, Eurosurveillance 2014 
* Riley et al. Five challenges for spatial epidemic models, Epidemics 2015  
* Villabona-Arenas et al. Epidemiological dynamics of an urban Dengue 4 outbreak in São Paulo, Brazil, PeerJ 2016  
* WHO Ebola Response Team. Ebola Virus Disease in West Africa - The First 9 Months of the Epidemic and Forward Projections, New England Journal of Medicine 2014  
* WHO Ebola Response Team. 5, Ebola epidemic after one year - slowing but not yet under control, New England Journal of Medicine 2015



