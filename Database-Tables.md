The database tables created for the NAI Audit functionality are created via a script (VulnNaiAudit_DB_Create.sql) that is included at the top level of the zip file. You can refer to this file for details on these tables.

The vuln_nai_audit table stores the NAI Audit metadata. The key that uniquely identifies a records is composed from application ID + Request ID (componentuse_id) + Component ID + Vulnerability ID.

The vuln_nai_audit_change_history table is an audit trail of NAI Audit metadata changes. Each time an auditor changes NAI Audit metadata, a record is written to this table.