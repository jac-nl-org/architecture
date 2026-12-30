# ADR-046: Control-Plane Integration with metadata-as-a-service

**Status**: Proposed  
**Date**: 2026-11-18  
**Author**: Platform Architecture Team  
**Related Documents**:
- [European Cloud Provider Storage Comparison](../implementation/summaries/2026-11-18_european-cloud-provider-storage-comparison.md)
- [Platform Storage: Target Architecture Alignment and Implementation Roadmap](../../feature-plans/2026-11-15_platform-storage-target-alignment.md)

---

## Context and Problem Statement

The platform requires a **control-plane** to manage storage, workload, network, access, and data distribution information across all **16 targets** (4 regions × 4 providers: Azure, AWS, Euro CSP, On Prem).

Currently, **metadata-as-a-service** exists as a registry for platform metadata. The question is: **How should we integrate control-plane capabilities with the existing metadata-as-a-service?**

### Key Requirements

The control-plane must:

1. **Track Storage Resources**: All storage buckets/containers across all 16 targets, including:
   - Provider type (OVHcloud, AWS S3, Azure Blob, ADLS Gen2, Swift, etc.)
   - Region/location
   - Storage class (Standard, IA, Archive, etc.)
   - Access policies and ACLs

2. **Manage Workload Placement**: Map services to appropriate storage based on:
   - Target region requirements
   - Provider availability
   - Cost optimization
   - Performance requirements

3. **Enforce Network Policies**: Track and manage:
   - Service endpoints
   - Connectivity between services and storage
   - Data transfer paths
   - Public vs private connectivity decisions

4. **Govern Access**: Manage:
   - Tenant isolation
   - Project/service-level permissions
   - Service account credentials
   - Audit trails

5. **Optimize Data Distribution**: Track and optimize:
   - Data location across regions/providers
   - Access patterns
   - Data movement costs
   - Replication and backup policies

6. **Support 16-Target Matrix**: Handle the specific complexity of:
   - European Cloud Service Provider (EC-*) targets
   - On-prem (OP-*) targets
   - Hyperscaler (AZ-*, AWS-*) targets
   - Regional variations (EU, RANZ, NA, SA)

### Current State

- **metadata-as-a-service**: Provides registry functionality for platform metadata
- **platform-storage**: Provides storage abstraction layer with provider adapters
- **No centralized control-plane**: Each component manages its own metadata

### Problem

Without a control-plane, we face:
- **Fragmented metadata**: Storage, workload, network, and access info in separate systems
- **No global visibility**: Cannot see the full picture of resource distribution
- **Manual configuration**: Target mappings, provider selections require manual setup
- **No cost optimization**: Cannot enforce cost-saving patterns across the platform
- **Difficult governance**: Tenant isolation and access control are inconsistent

---

## Decision Drivers

| Driver | Importance | Explanation |
|--------|------------|-------------|
| **Single Source of Truth** | ⭐⭐⭐⭐⭐ | Avoid metadata duplication and inconsistency |
| **Rapid Deployment** | ⭐⭐⭐⭐ | Need solution quickly for 16-target matrix |
| **Cost Efficiency** | ⭐⭐⭐⭐⭐ | Must implement cost optimization from [2026-11-18 analysis](../feature-plans/2026-11-18_european-cloud-provider-storage-comparison.md) |
| **Scalability** | ⭐⭐⭐⭐ | Must handle 16 targets and future growth |
| **Flexibility** | ⭐⭐⭐⭐ | Must support multiple providers and on-prem |
| **Maintainability** | ⭐⭐⭐⭐ | Team can support the solution long-term |
| **Multi-Tenancy** | ⭐⭐⭐⭐⭐ | Must isolate tenant data and access |
| **Integration Complexity** | ⭐⭐⭐ | Minimize disruption to existing components |

---

## Options Considered

### Option 1: Extend metadata-as-a-service (RECOMMENDED)

**Description**: Enhance the existing metadata-as-a-service to include control-plane capabilities.

**Changes Required**:
- Add **Storage Catalog** schema for buckets, containers, endpoints
- Add **Provider Registry** for all 4 provider types with regional configs
- Add **Target Mapping** entity to link targets to providers
- Add **Cost Tracking** schema (egress/ingress fees, storage costs)
- Add **Placement Engine** to determine optimal provider for each target
- Add **Data Distribution** tracking for data location and movement

**Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                 metadata-as-a-service + Control-Plane        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                    Metadata Registry                │    │
│  │  • Services, Deployments, Endpoints                 │    │
│  │  • Configurations, Dependencies                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Storage & Provider Catalog             │    │
│  │  • Buckets/Containers (NEW)                         │    │
│  │  • Provider Configurations (NEW)                   │    │
│  │  • Target Mappings (NEW)                           │    │
│  │  • Storage Classes (NEW)                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                 Control-Plane Logic                 │    │
│  │  • Placement Engine (NEW)                         │    │
│  │  • Cost Optimization (NEW)                        │    │
│  │  • Data Distribution Manager (NEW)                 │    │
│  │  • Access Governance (NEW)                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                      APIs                            │    │
│  │  • REST API (Extended)                             │    │
│  │  • GraphQL API (Optional)                          │    │
│  │  • Control-Plane API (NEW)                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    Platform Components                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ platform-   │  │ platform-   │  │   Other     │            │
│  │ storage     │  │ compute     │  │  services   │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

**Pros**:
- ✅ Single source of truth for all metadata
- ✅ Reuse existing registry patterns and infrastructure
- ✅ Consistent API across all metadata types
- ✅ Already designed for multi-tenant scenarios
- ✅ No new service to deploy and maintain
- ✅ Atomic updates across metadata and control-plane
- ✅ Strong consistency guarantees

**Cons**:
- ❌ Increases complexity of metadata-as-a-service
- ❌ Mixes registry (data) with control-plane (logic)
- ❌ Larger service with more dependencies
- ❌ Risk of bloating the service over time
- ❌ Single point of failure for both metadata and control-plane

---

### Option 2: Separate Control-Plane Service

**Description**: Create a new **platform-control-plane** service that consumes metadata from metadata-as-a-service.

**Architecture**:
```
┌─────────────────────┐       ┌─────────────────────┐
│  metadata-as-a-     │       │  platform-control-  │
│  service             │◄──────► plane              │
│                     │       │                     │
│ • Registry only     │       │ • Placement Engine  │
│ • Pure metadata     │       │ • Cost Optimization │
│ • No control logic  │       │ • Data Distribution │
│                     │       │ • Access Governance │
└─────────────────────┘       └─────────────────────┘
         │                              │
         ▼                              ▼
┌─────────────────────┐       ┌─────────────────────┐
│  Platform Components│       │  Metadata Cache     │
│                     │       │  (Optional)          │
└─────────────────────┘       └─────────────────────┘
```

**Pros**:
- ✅ Separation of concerns (registry vs control-plane)
- ✅ metadata-as-a-service remains focused and simple
- ✅ Control-plane can evolve independently
- ✅ Different scaling requirements can be met separately
- ✅ Clear ownership boundaries

**Cons**:
- ❌ Additional service to maintain
- ❌ Need to synchronize metadata between services
- ❌ Potential for inconsistency
- ❌ More complex deployment
- ❌ Network latency between services

---

### Option 3: Hybrid - metadata-as-a-service as Data Layer + Separate Control-Plane

**Description**: Use metadata-as-a-service purely as the data layer, and build control-plane logic as a separate service that reads from and writes to it.

**Architecture**:
```
┌─────────────────────┐       ┌─────────────────────┐
│  metadata-as-a-     │       │  platform-control-  │
│  service             │◄──────► plane              │
│  (Data Layer)        │   ►   │  (Logic Layer)      │
│                     │   ↓   │                     │
│ • Full metadata     │   ►   │ • Reads metadata    │
│   schema extended   │   ↓   │ • Writes decisions  │
│ • Includes storage, │       │ • Placement logic   │
│   providers, etc.   │       │ • Cost optimization │
└─────────────────────┘       └─────────────────────┘
         ▲                              │
         │                              ▼
┌─────────────────────┐       ┌─────────────────────┐
│  Platform Components│       │  Control-Plane      │
│                     │       │  Database (optional) │
└─────────────────────┘       └─────────────────────┘
```

**Pros**:
- ✅ Clean separation: data layer vs logic layer
- ✅ metadata-as-a-service remains simple registry
- ✅ Control-plane can scale independently
- ✅ Can add control-plane database for complex queries
- ✅ Flexibility to swap out either layer

**Cons**:
- ❌ Still two services to maintain
- ❌ Need to keep metadata synchronized
- ❌ More complex than Option 1
- ❌ Decision data stored separately from metadata

---

## Decision Outcome

**Chosen Option**: **Option 1 - Extend metadata-as-a-service**

**Rationale**:

1. **Single Source of Truth (⭐⭐⭐⭐⭐)**: The primary driver. Having all metadata and control-plane decisions in one place eliminates consistency issues and provides a single API for all platform management.

2. **Rapid Deployment (⭐⭐⭐⭐)**: We can start using the extended metadata-as-a-service immediately. No need to design, deploy, and integrate a separate service.

3. **Cost Efficiency (⭐⭐⭐⭐⭐)**: The cost optimization patterns from [2026-11-18 analysis](../feature-plans/2026-11-18_european-cloud-provider-storage-comparison.md) can be implemented directly in the metadata layer, where they have access to all relevant data.

4. **Existing Patterns**: metadata-as-a-service already has patterns for:
   - Multi-tenancy
   - Service registrations
   - Configuration management
   - REST APIs
   - We can extend these patterns rather than reinvent them.

5. **Atomicity**: Control-plane decisions (like placement) can be made atomically with metadata updates, ensuring consistency.

6. **Simpler Architecture**: One service to deploy, monitor, and scale vs two.

**Key Insight**: The control-plane is fundamentally about **metadata management** - deciding where things should be and tracking where they are. This naturally fits with metadata-as-a-service's purpose.

---

## Detailed Design

### Schema Extensions

#### 1. Storage Catalog

```python
@dataclass
class StorageResource:
    """Represents a storage bucket/container."""
    id: str
    name: str
    provider: str  # s3, azure_blob, ovhcloud, swift, etc.
    region: str    # eu-west-1, us-east-1, gra, etc.
    storage_class: str  # standard, ia, archive, etc.
    endpoint: str  # https://s3.gra.io.cloud.ovh.net
    target_id: str | None  # Which target this serves (EC-EU, AZ-NA, etc.)
    tenant_id: str
    project_id: str | None
    service_id: str | None
    access_policy_id: str | None
    metadata: dict[str, Any]
    created_at: datetime
    updated_at: datetime


@dataclass
class StorageClass:
    """Defines storage classes and their costs."""
    id: str
    provider: str
    region: str
    name: str  # standard, infrequent_access, cold, archive
    cost_per_gb_month: float
    min_storage_duration_days: int | None
    retrieval_cost_per_gb: float | None
    egress_cost_per_gb: float
    ingress_cost_per_gb: float
    description: str
```

#### 2. Provider Registry

```python
@dataclass
class StorageProvider:
    """Registry of storage providers and their capabilities."""
    id: str
    name: str  # ovhcloud, aws_s3, azure_blob, azure_adls, swift
    display_name: str
    type: str  # cloud, on_prem, hybrid
    s3_compatible: bool
    supports_hierarchical_namespace: bool
    regions: list[str]
    
    # Cost metadata
    default_egress_cost_per_gb: float
    default_ingress_cost_per_gb: float
    
    # Adapter information
    adapter_module: str  # platform_storage.infrastructure.s3
    adapter_class: str   # S3StorageRepository
    
    # Availability
    available_for_targets: list[str]  # EC-EU, AZ-NA, etc.
    
    metadata: dict[str, Any]


@dataclass
class ProviderRegion:
    """Provider-specific region configuration."""
    id: str
    provider_id: str
    region_code: str  # gra, us-east-va, eu-west-1
    display_name: str
    endpoint_format: str  # Template for endpoint URL
    available: bool
    storage_classes: list[str]  # References to StorageClass
    
    # Connectivity
    supports_public_internet: bool
    supports_private_connectivity: bool
    private_connectivity_types: list[str]
```

#### 3. Target Mapping

```python
@dataclass
class Target:
    """Platform target definition."""
    id: str  # EC-EU, AZ-RANZ, OP-NA, etc.
    name: str
    region: str  # europe, australia_nz, north_america, south_america
    provider_type: str  # euro_csp, azure, aws, on_prem
    
    # Primary storage for this target
    primary_storage_provider_id: str | None
    secondary_storage_provider_id: str | None
    
    # Override configurations
    storage_overrides: dict[str, Any] | None


@dataclass
class TargetStorageMapping:
    """Explicit mapping of storage to targets."""
    id: str
    target_id: str
    storage_resource_id: str
    priority: int  # 1 = primary, 2 = secondary, etc.
    weight: float | None  # For load-balanced access
    
    # Cost tracking
    estimated_monthly_cost: float | None
    actual_monthly_cost: float | None
    last_cost_update: datetime | None
```

#### 4. Cost Tracking

```python
@dataclass
class CostEvent:
    """Record of a cost-incurring event."""
    id: str
    timestamp: datetime
    event_type: str  # upload, download, api_call, storage, egress, ingress
    
    # Context
    tenant_id: str
    project_id: str | None
    service_id: str | None
    user_id: str | None
    
    # Resource
    storage_resource_id: str | None
    provider: str
    region: str
    
    # Metrics
    bytes_transferred: int | None
    duration_seconds: float | None
    operations_count: int | None
    
    # Cost
    cost_usd: float
    currency: str = "USD"
    
    # Metadata
    target_id: str | None
    source_ip: str | None
    metadata: dict[str, Any]


@dataclass
class CostAggregate:
    """Aggregated cost data."""
    id: str
    granularity: str  # minute, hour, day, week, month
    start_time: datetime
    end_time: datetime
    
    # Dimensions
    tenant_id: str | None
    project_id: str | None
    service_id: str | None
    provider: str | None
    region: str | None
    storage_resource_id: str | None
    target_id: str | None
    
    # Aggregated metrics
    total_bytes_ingress: int
    total_bytes_egress: int
    total_operations: int
    total_cost_usd: float
    
    # Additional aggregations
    avg_cost_per_gb_ingress: float | None
    avg_cost_per_gb_egress: float | None
    peak_bytes_transferred: int | None
```

#### 5. Data Distribution

```python
@dataclass
class DataLocation:
    """Tracks where data is physically stored."""
    id: str
    data_id: str  # Unique identifier for the data
    storage_resource_id: str
    path: str  # bucket/key or container/blob
    
    # Metadata
    size_bytes: int
    content_type: str | None
    storage_class: str
    last_accessed: datetime | None
    last_modified: datetime | None
    
    # Tenancy
    tenant_id: str
    project_id: str | None
    service_id: str | None
    
    # Distribution metadata
    is_replicated: bool
    replication_sources: list[str] | None  # IDs of source locations
    replication_targets: list[str] | None  # IDs of target locations


@dataclass
class DataAccessPattern:
    """Tracks how data is accessed."""
    id: str
    data_id: str
    
    # Access metrics
    read_count: int
    write_count: int
    bytes_read: int
    bytes_written: int
    
    # Temporal patterns
    last_read: datetime | None
    last_write: datetime | None
    read_frequency: str | None  # hourly, daily, weekly, monthly
    write_frequency: str | None
    
    # Geographic patterns
    primary_access_region: str | None
    access_regions: list[str]
    
    # Cost implications
    estimated_egress_cost: float | None
```

---

### Control-Plane Logic Extensions

#### 1. Placement Engine

```python
class PlacementEngine:
    """Determines optimal storage placement for a given target."""
    
    def __init__(self, metadata_service: MetadataService):
        self.metadata = metadata_service
    
    def get_optimal_storage(
        self,
        target_id: str,
        requirements: StorageRequirements
    ) -> StorageResource:
        """
        Get the optimal storage resource for a target.
        
        Implements the strategy from [2026-11-18 analysis]:
        - European-first approach (OVHcloud where available)
        - Fallback to hyperscalers for gaps (Brazil, NZ)
        - Cost optimization (prefer no egress fees)
        """
        target = self.metadata.get_target(target_id)
        
        # Strategy 1: Check if European provider is available for this target
        if target.provider_type == "euro_csp":
            # Try OVHcloud first
            ovhcloud_storage = self.metadata.find_storage(
                provider="ovhcloud",
                region=target.region
            )
            if ovhcloud_storage:
                return ovhcloud_storage
            
            # Try other European providers
            upcloud_storage = self.metadata.find_storage(
                provider="upcloud",
                region=target.region
            )
            if upcloud_storage:
                return upcloud_storage
        
        # Strategy 2: Fall back to appropriate hyperscaler
        if target.region == "south_america":
            # No European provider covers Brazil
            return self.metadata.find_storage(
                provider="aws",
                region="sa-east-1"
            )
        
        if target.region == "australia_nz":
            # OVHcloud covers Australia but not NZ
            if target.id.endswith("-AU"):
                return self.metadata.find_storage(
                    provider="ovhcloud",
                    region="ap-southeast-syd"
                )
            else:  # NZ
                return self.metadata.find_storage(
                    provider="aws",
                    region="ap-southeast-4"
                )
        
        # Default: Use target's configured primary storage
        if target.primary_storage_provider_id:
            return self.metadata.get_storage(target.primary_storage_provider_id)
        
        raise NoStorageAvailableError(target_id)
    
    def get_cost_optimized_placement(
        self,
        data_size_gb: int,
        access_pattern: DataAccessPattern,
        target_preferences: list[str]
    ) -> StoragePlacement:
        """
        Get placement that minimizes cost based on access patterns.
        
        Implements patterns from [Cost Optimization Strategy]:
        - Pattern 1: Process-at-Source (store near compute)
        - Pattern 2: Central Processing Hub (store in OVHcloud)
        - Pattern 3: Regional Processing (store in region, sync results)
        """
        # Implementation based on cost analysis
        pass
```

#### 2. Cost Optimization Engine

```python
class CostOptimizationEngine:
    """Generates cost optimization recommendations."""
    
    def __init__(self, metadata_service: MetadataService):
        self.metadata = metadata_service
    
    def analyze_storage_costs(self, tenant_id: str) -> list[OptimizationRecommendation]:
        """Analyze storage costs and generate recommendations."""
        recommendations = []
        
        # Get all storage for this tenant
        storages = self.metadata.get_storage_resources(tenant_id=tenant_id)
        
        for storage in storages:
            provider = self.metadata.get_provider(storage.provider)
            
            # Recommendation: Move from high-egress to no-egress providers
            if provider.default_egress_cost_per_gb > 0.05:
                ovhcloud_alternatives = self.metadata.find_alternative_storages(
                    storage=storage,
                    max_egress_cost=0.00
                )
                
                if ovhcloud_alternatives:
                    # Calculate savings
                    current_monthly_egress = self._estimate_monthly_egress(storage)
                    current_cost = current_monthly_egress * provider.default_egress_cost_per_gb
                    new_cost = 0  # OVHcloud has no egress fees
                    savings = current_cost
                    
                    recommendations.append(OptimizationRecommendation(
                        type="storage_migration",
                        title=f"Move {storage.name} from {storage.provider} to OVHcloud",
                        description=f"Save ${savings:.2f}/month on egress fees",
                        current_cost_usd=current_cost,
                        estimated_savings_usd=savings,
                        affected_resources=[storage.id],
                        priority="high",
                        confidence=0.9
                    ))
            
            # Recommendation: Use appropriate storage class
            if storage.storage_class == "standard":
                access_pattern = self.metadata.get_data_access_pattern(storage.id)
                if access_pattern and access_pattern.read_frequency == "monthly":
                    # Move to infrequent access
                    standard_cost = self._get_storage_cost(storage, "standard")
                    ia_cost = self._get_storage_cost(storage, "infrequent_access")
                    savings = (standard_cost - ia_cost) * storage.size_gb
                    
                    recommendations.append(OptimizationRecommendation(
                        type="storage_class_change",
                        title=f"Move {storage.name} to Infrequent Access",
                        description=f"Save ${savings:.2f}/month based on access pattern",
                        current_cost_usd=standard_cost * storage.size_gb,
                        estimated_savings_usd=savings,
                        affected_resources=[storage.id],
                        priority="medium",
                        confidence=0.8
                    ))
        
        return recommendations
    
    def analyze_connectivity(self) -> list[OptimizationRecommendation]:
        """Analyze connectivity costs and generate recommendations."""
        recommendations = []
        
        # Check for high egress from AWS/Azure/GCP
        high_egress_providers = ["aws", "azure", "gcs"]
        
        for provider_name in high_egress_providers:
            provider = self.metadata.get_provider(provider_name)
            storages = self.metadata.get_storage_resources(provider=provider_name)
            
            for storage in storages:
                # Get monthly egress
                egress_bytes = self.metadata.get_monthly_egress(storage.id)
                egress_gb = egress_bytes / (1024 ** 3)
                
                if egress_gb > 50 * 1024:  # >50 TB
                    recommendations.append(OptimizationRecommendation(
                        type="connectivity_change",
                        title=f"Consider private connectivity for {storage.name}",
                        description=f"Egress: {egress_gb:.0f} GB/month (>50 TB threshold)",
                        current_cost_usd=egress_gb * provider.default_egress_cost_per_gb,
                        estimated_savings_usd=self._estimate_private_connectivity_savings(
                            storage, egress_gb
                        ),
                        affected_resources=[storage.id],
                        priority="high",
                        confidence=0.85
                    ))
        
        return recommendations
```

#### 3. Data Distribution Manager

```python
class DataDistributionManager:
    """Manages data distribution across regions and providers."""
    
    def __init__(self, metadata_service: MetadataService):
        self.metadata = metadata_service
    
    def ensure_data_locality(
        self,
        data_id: str,
        target_id: str,
        access_pattern: DataAccessPattern
    ) -> DataLocation:
        """
        Ensure data is stored in the same region as the target.
        
        Implements the principle: Store data close to where it's processed
        to minimize egress costs.
        """
        target = self.metadata.get_target(target_id)
        data_location = self.metadata.get_data_location(data_id)
        
        if not data_location:
            # Data doesn't exist yet, create it in the target's region
            storage = self.metadata.get_primary_storage(target_id)
            return self._create_data_location(data_id, storage)
        
        # Check if data is in the same region as target
        storage = self.metadata.get_storage(data_location.storage_resource_id)
        if self._is_same_region(storage.region, target.region):
            return data_location
        
        # Need to migrate data
        target_storage = self.metadata.get_primary_storage(target_id)
        
        # Only migrate if cost-effective
        if self._is_migration_cost_effective(data_location, target_storage, access_pattern):
            return self._migrate_data(data_location, target_storage)
        
        return data_location
    
    def _is_migration_cost_effective(
        self,
        current_location: DataLocation,
        target_storage: StorageResource,
        access_pattern: DataAccessPattern
    ) -> bool:
        """Calculate if migration is cost-effective."""
        # Get current egress cost from current location
        current_provider = self.metadata.get_provider(
            current_location.storage_resource_id
        )
        
        # Estimate future access
        estimated_future_egress = self._estimate_future_egress(
            access_pattern, current_location.size_bytes
        )
        
        # Current cost
        current_cost = estimated_future_egress * current_provider.default_egress_cost_per_gb
        
        # Target cost (OVHcloud has no egress)
        target_provider = self.metadata.get_provider(target_storage.provider)
        target_cost = estimated_future_egress * target_provider.default_egress_cost_per_gb
        
        # Migration cost (one-time)
        migration_cost = current_location.size_bytes / (1024 ** 3) * current_provider.default_egress_cost_per_gb
        
        # ROI: Migration pays for itself within 3 months
        monthly_savings = current_cost - target_cost
        return migration_cost < (monthly_savings * 3)
```

---

## Implementation Plan

### Phase 1: Schema Extensions (2-3 weeks)

**Tasks**:
- [ ] Extend metadata-as-a-service database schema with StorageResource, StorageClass, StorageProvider, ProviderRegion
- [ ] Add Target and TargetStorageMapping entities
- [ ] Add CostEvent and CostAggregate for cost tracking
- [ ] Add DataLocation and DataAccessPattern for distribution tracking
- [ ] Create migration scripts for existing metadata

**Deliverables**:
- Extended database schema
- Migration scripts
- Updated data models

### Phase 2: Core Control-Plane Logic (3-4 weeks)

**Tasks**:
- [ ] Implement PlacementEngine
- [ ] Implement CostOptimizationEngine
- [ ] Implement DataDistributionManager
- [ ] Integrate with platform-storage for storage operations
- [ ] Add API endpoints for control-plane operations

**Deliverables**:
- Placement engine
- Cost optimization engine
- Data distribution manager
- REST API extensions

### Phase 3: Integration & Testing (2-3 weeks)

**Tasks**:
- [ ] Integrate with all platform services
- [ ] Set up cost tracking for all storage operations
- [ ] Implement data distribution policies
- [ ] Create dashboards for visibility
- [ ] Write integration tests for all 16 targets

**Deliverables**:
- Full platform integration
- Cost tracking operational
- Data distribution policies enforced
- Monitoring dashboards

### Phase 4: Optimization & Polish (2 weeks)

**Tasks**:
- [ ] Add anomaly detection for unusual patterns
- [ ] Implement forecasting for capacity planning
- [ ] Add multi-tenancy features
- [ ] Optimize performance for large-scale queries
- [ ] Add comprehensive documentation

**Deliverables**:
- Production-ready control-plane
- Full documentation
- Performance benchmarks

---

## Consequences

### Positive Consequences

1. **Single Source of Truth**: All metadata and control-plane decisions in one place
2. **Consistency**: Atomic updates ensure metadata and decisions stay in sync
3. **Simplified Architecture**: One service to deploy, monitor, and scale
4. **Faster Development**: Leverage existing patterns and infrastructure
5. **Better Visibility**: Complete picture of platform resources and costs
6. **Cost Savings**: Immediate implementation of cost optimization patterns
7. **Multi-Tenancy**: Built-in support for tenant isolation

### Negative Consequences

1. **Increased Complexity**: metadata-as-a-service becomes larger and more complex
2. **Single Point of Failure**: Both metadata and control-plane in one service
3. **Tighter Coupling**: Control-plane logic tightly coupled with metadata
4. **Migration Risk**: Existing consumers may need to update to new API
5. **Scaling Challenges**: Need to ensure service can handle increased load

### Mitigation Strategies

| Risk | Mitigation |
|------|------------|
| Increased Complexity | Modular design with clear separation between registry and control-plane components |
| Single Point of Failure | High availability deployment, regular backups, disaster recovery plan |
| Tighter Coupling | Well-defined interfaces between registry and control-plane components |
| Migration Risk | Versioned APIs, backward compatibility, gradual rollout |
| Scaling Challenges | Horizontal scaling, caching, query optimization |

---

## Alternatives Considered

See [Options Considered](#options-considered) section above.

---

## Related ADRs

- [ADR-044: Flux GitOps Control Plane Direction](ADR-044-flux-gitops-control-plane-direction.md)
- [ADR-045: Standard K8s Deployment Structure](ADR-045-standard-k8s-deployment-structure.md)

---

## Notes

This ADR assumes that metadata-as-a-service has the capacity and architectural foundation to support these extensions. If analysis reveals that the existing service cannot support this level of extension, we should reconsider Option 3 (Hybrid approach).

The cost optimization patterns referenced in this ADR are documented in detail in [European Cloud Provider Storage Comparison](../feature-plans/2026-11-18_european-cloud-provider-storage-comparison.md).
