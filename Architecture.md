# Architecture #

### Overview ###

At a high level, the data warehouse consists a three main components: an ingest process, the warehouse, and front end interfaces. Supporting components include orchestration and validation, an editorial interface, and monitoring and logging. Here is an overview of the system with a link to the [latest architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link):

<img width="943" alt="image" src="https://github.com/user-attachments/assets/952ad6ba-ad46-4699-a597-2a17a3453193">


### Orchestration ###

The warehouse currently uses [Prefect](https://docs.prefect.io) to schedule and monitor workflows. Here is an overview of the components, which is on page 2 of the [architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link):

<img width="881" alt="image" src="https://github.com/user-attachments/assets/5e9457c1-74c3-4c07-8311-1310cb2692e7">
