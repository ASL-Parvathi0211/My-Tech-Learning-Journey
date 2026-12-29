# Business Continuity: Fault Tolerance and Backups
## Business Continuity
  - Some basic risk management strategies to deal with disruptions so productivity issues are minimized. That's where something known as business continuity comes in.
  - Business continuity is having a plan to deal with difficult situations so an organization can continue to function with as little disruption as possible.
  - Whether it's a business or charity, all organizations must know how they can keep going under any circumstances.

## Fault Tolerance
  - Business continuity is built upon fault tolerance.
  - That's the ability of a system to continue operating without interruption when one or more of its components fail.
  - Fault tolerance anticipates disruption and develops contingency plans. Fault-tolerant design systems have no single points of failure, so if one part of a system goes down, it doesn't take down the entire system.

- Redundancy
  - The cost of a system outage is a crucial consideration of a business continuity plan, as is having a strategy to minimize the effects of system outages. This is known as redundancy.
  - The broad categories of redundancy include system, network, and hardware. System redundancy augments the fault tolerance levels of the existing system. Network redundancy allows data to be re-routed to an alternate path until all systems are functional
  - Hardware redundancy serves as a solution to a disabled server.
  - Redundancy or replication refers to the additional capacity of a computer network above what is needed for normal operation in the case of an outage or other disruption of operation.
  - Think of it as a safety net for the almost inevitable system or component failure. It's got a backup system at the ready. There are five common types of redundancy.
    1. Data Redundancy
      - The first type of redundancy is data redundancy. It's implemented through backups.
      - Data redundancy occurs when the same piece of data exists in multiple places.
      - Unfortunately, data redundancy can cause data inconsistency, which can provide a company with unreliable and/or meaningless information.
      - One example of this is to have multiple versions of the same file on a network.
      - As such, real-time syncing of the data across all its backups is vital for all copies to be consistent with one another.
    
    2. RAID Redundancy
      - The next type of redundancy is known as a redundant array of independent disks, or RAID. RAID has three varieties and provides server hardware failover redundancy.
      - RAID 0 improves performance by stripping data across multiple disks but does not offer fault tolerance. If one disk in a RAID 0 array fails, all data on the array is lost.
      - In a RAID 1 system, there's an exact copy or mirror of a set of data on two or more disks.
      - In a RAID 5 group, there are a minimum of three hard disk drives, or HDDs, and no maximum. RAID 5 is considered one of the most secure RAID configurations.
      
    3. Network Redundancy
      - Network redundancy is the process of adding additional network devices and lines of communication to help ensure network availability and decrease the risk of failure.
      - Some of the features of network redundancy are multiple adapter cards and/or ports for individual hosts.
      - load balancing, in which a networking solution is used to distribute traffic across multiple servers in a server farm.
      - There are multiple network paths between nodes, and routers can detect failed links and choose to reroute data by finding alternate paths for it.
      
    4. Site Redundancy
      - Site redundancy is the ability to lose an entire site without losing signaling or application state data.
      - It guards against total loss of operations due to a natural disaster or major network failure.
      - This type of redundancy employs the process of replication to synchronize data among multiple sites and ensure data access.
      
    5. Power Redundancy
      - Power redundancy is having two independent power sources. If one power source has an interruption, the other source activates.
      - This eliminates downtime from the loss of the primary power source.
      - One way to augment a power redundancy scheme is to use an uninterruptible power supply, or UPS. A UPS adds a layer of protection if something as expensive as a backup power generator is not feasible.

## Backup Requirements
  - The point of backups is to create a copy of data that a business can restore from when a primary copy is damaged or unavailable.
  - Have a specific and sequential strategy for backups that identifies key backup concerns and selects appropriate backup types based on needs and resources.

## Backup methods
Backups restore data. Backup methods include the following:.
  - Full, which creates copies of all files.
  - Incremental backups copy only those files that have been altered since the last backup of any kind, full or incremental.
  - Differential, which saves only the difference in the data since the last full backup, and daily, which keeps a backup of just those files that have been modified the same day the backup is done.

## Backup storage device
  - A backup storage device is used to make copies of data that is actively in use.
  - Backup media provide redundancy of data residing on primary storage. Should the primary storage medium, such as a hard disk drive or HDD, fail or become corrupted, the original data can be recovered from copies on the backup hardware.
  - Examples of backup devices include a USB drive, an external hard drive, a local area network (LAN), and tape.

## Backup Considerations
A backup strategy must balance these considerations.
  1. Costs.
   - You may have to buy hardware and software, pay for a maintenance agreement, and train your staff.

  2. Location.
   - Many businesses back up to the cloud, but consider keeping a copy of your data in an additional location too, as cloud outages do happen.

  3. Businesses need to know the requirements of each backup approach in storage, cost, and time. These factors impact the length of the backup procedure and the recovery.
  - Disaster Recovery Plan
    - Disaster recovery is an organization's strategy for restoring functionality to its IT infrastructure.
    - This plan must explain the actions to be taken after a disaster.
    - It involves strategies for specific scenarios to ensure continuity. A swift recovery depends on plans that are specific, imaginative, and comprehensive.
    - The choice of disaster recovery methods depends upon needs and resources.
