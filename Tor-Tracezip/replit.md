# TOR Traffic Correlation Analysis System

## Overview

A full-stack forensic web application for probabilistic TOR traffic correlation analysis, designed for police cyber forensics investigations. The system provides investigative leads through statistical pattern matching and traffic correlation analysis.

**Critical Legal Disclaimer**: This system provides probabilistic correlation analysis only. It does NOT claim to de-anonymize TOR traffic. All results should be treated as investigative leads requiring independent verification.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend Architecture
- **Framework**: Python FastAPI running on port 5000
- **Database**: SQLite (`forensics.db`) with direct SQL queries via sqlite3
- **Entry Point**: `Tor-Trace/run.py` launches uvicorn server pointing to `backend.main:app`

**Core Components**:
- `backend/main.py` - FastAPI application with CORS middleware, router registration, and startup initialization
- `backend/database.py` - SQLite connection management and schema initialization
- `backend/models/schemas.py` - Pydantic models for API request/response validation
- `backend/routers/` - API endpoint modules (nodes, sessions, analysis, reports)
- `backend/services/` - Business logic services (correlation engine, TOR simulator, PCAP analyzer, report generator)

**Database Tables**:
- `tor_nodes` - TOR relay descriptors (fingerprint, nickname, IP, bandwidth, flags, country)
- `traffic_sessions` - Traffic capture sessions with metadata
- `packets` - Individual packet data linked to sessions
- `analyses` - Correlation analysis results with confidence scores
- `reports` - Generated PDF forensic reports

### Frontend Architecture
- **Framework**: React 19 with Vite 7 build tool
- **Styling**: Tailwind CSS 3 with dark cyber-forensics theme
- **Routing**: React Router DOM for SPA navigation
- **State Management**: Component-level state with API calls via Axios

**Page Structure**:
- Dashboard - System overview and quick actions
- Nodes - TOR node management and simulation
- Timeline - Traffic session visualization
- Analysis - Correlation analysis interface
- Reports - PDF report generation and management

### API Design
RESTful API with `/api` prefix:
- `/api/stats` - System statistics
- `/api/nodes/` - TOR node CRUD operations
- `/api/sessions/` - Traffic session management
- `/api/analysis/` - Correlation analysis operations
- `/api/reports/` - PDF report generation

### Development Server Configuration
- Backend runs on port 5000
- Frontend dev server runs on port 5173 with proxy to backend
- CORS enabled for all origins during development

## External Dependencies

### Backend Python Libraries
- **FastAPI** - Web framework with automatic OpenAPI documentation
- **uvicorn** - ASGI server for running FastAPI
- **sqlite3** - Database connectivity (Python standard library)
- **pydantic** - Data validation and serialization
- **stem** - TOR relay descriptor collection and simulation
- **pyshark** - PCAP file analysis and packet parsing
- **pandas/numpy** - Statistical analysis and data processing
- **networkx** - TOR circuit graph modeling
- **reportlab** - PDF forensic report generation
- **python-multipart** - File upload handling

### Frontend JavaScript Libraries
- **React 19** - UI component library
- **Vite 7** - Build tool and dev server
- **Tailwind CSS 3** - Utility-first CSS framework
- **Axios** - HTTP client for API requests
- **React Router DOM 7** - Client-side routing
- **Recharts 3** - Data visualization charts
- **Lucide React** - Icon components

### External Services
- Google Analytics (GA4) - Analytics tracking (placeholder ID in index.html)
- No external APIs required - all TOR data is simulated locally