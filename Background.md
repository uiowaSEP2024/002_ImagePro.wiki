# Background

The realm of medical imaging technology, including Magnetic Resonance Imaging (MRI) and Computer Tomography (CT), has witnessed significant advancements due to technological progress. These technologies not only offer high precision in diagnostics but have also become more accessible and cost-effective. Consequently, there's a rising trend in their usage, leading to an increased volume of medical imaging performed annually.

A key aspect of medical imaging is the vast amount of data it generates, some of which may not be immediately discernible. Advanced Medical Imaging tools enhance the clarity of this information, thereby aiding physicians in diagnosis and treatment planning. With the recent surge in Artificial Intelligence, the development of these tools has accelerated, propelling the medical imaging industry forward. This industry is now a burgeoning field, estimated to be worth over $40 billion as of 2023, and is expected to continue growing. Innovations such as automated brain tumor detection and segmentation are prime examples of the capabilities of modern medical imaging technologies.

# Needs

Despite the potential, medical imaging companies face significant barriers, particularly due to stringent regulations surrounding patient data protection. These regulations necessitate a robust and complex infrastructure to manage sensitive patient data securely.

Our solution involves the creation of a comprehensive system using Amazon Web Services (AWS). AWS offers a range of cloud computing resources, including secure data storage, scalable computing power, and advanced security measures, ensuring compliance with healthcare regulations like HIPAA (Health Insurance Portability and Accountability Act) in the United States.

# Technology

Our mission is to provide a complete Enterprise system for medical imaging companies, enabling them to concentrate on enhancing their products while we manage the underlying infrastructure and security.

## Typical Medical Imaging Product

A common practice in the industry is the distribution and deployment of medical imaging software as Docker containers. This approach allows for seamless integration and scalability. Docker containers encapsulate the software, its environment, and dependencies, ensuring consistency across different deployment scenarios. The typical workflow involves inputting medical imaging data into the tool, which then processes the data and generates the required output.

## Data Flow

Medical images are typically stored in Picture Archiving and Communication Systems (PACS). Communication with PACS systems is generally restricted to other PACS systems. To integrate with this setup, our system includes an internal PACS server capable of interfacing with the hospital's PACS. Upon receiving data, our system triggers the execution of the relevant Docker container (the "Product"). The processed data is then sent back to the hospital's PACS system.
<img width="400" alt="Screenshot 2024-05-06 at 9 54 34 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/57544141/c98a403b-14d4-4605-95d1-3205de325e0b">


## Performance and Scaling

Client demands in medical imaging vary greatly. Some companies service dozens of hospitals, potentially processing thousands of imaging requests daily, while others may focus on rare diseases or single hospital collaborations.

To manage this variability, our system uses Kubernetes for orchestrating and scaling Docker containers. Kubernetes allows for dynamic resource allocation and scaling in response to workload changes, ensuring efficient use of AWS resources.

## Logging

During processing, it's essential to track various metrics like the number of jobs from each hospital, their statuses, and success rates. To achieve this, we utilize an AWS-based PostgreSQL database. This robust database system not only ensures secure data handling but also provides comprehensive data logging and analysis capabilities.

## User Interface

We will provide a web-based user interface for our clients and their customers, enabling them to monitor job statuses and access analytics such as job volumes. This interface, coupled with our backend system, provides insights into cost metrics and resource usage.
