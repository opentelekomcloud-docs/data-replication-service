:original_name: en-us_topic_0000002687887112.html

.. _en-us_topic_0000002687887112:

Updating the LTS Configuration
==============================

Function
--------

This API is used to update the LTS configuration of a task.

URI
---

PUT /v3/{project_id}/jobs/{job_id}/lts-log-switch

.. table:: **Table 1** URI parameters

   ========== ========= ====== ===================================
   Parameter  Mandatory Type   Description
   ========== ========= ====== ===================================
   project_id Yes       String Project ID of a tenant in a region.
   job_id     Yes       String Task ID.
   ========== ========= ====== ===================================

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                          |
   +==============+===========+========+======================================================+
   | Content-Type | Yes       | String | The content type. Its value is **application/json**. |
   +--------------+-----------+--------+------------------------------------------------------+
   | X-Auth-Token | Yes       | String | User token obtained from IAM.                        |
   +--------------+-----------+--------+------------------------------------------------------+

.. table:: **Table 3** Request body parameters

   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                           |
   +=================+=================+=================+=======================================================================================================+
   | job             | Yes             | object          | LTS information.                                                                                      |
   |                 |                 |                 |                                                                                                       |
   |                 |                 |                 | For details, see :ref:`job <en-us_topic_0000002687887112__en-us_topic_0000002473115358_request_job>`. |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------+

.. _en-us_topic_0000002687887112__en-us_topic_0000002473115358_request_job:

.. table:: **Table 4** job

   ============= ========= ======= ======================
   Parameter     Mandatory Type    Description
   ============= ========= ======= ======================
   log_group_id  Yes       String  Log group ID.
   log_stream_id Yes       String  Log stream ID.
   lts_enabled   Yes       Boolean Whether to enable LTS.
   ============= ========= ======= ======================

Response Parameters
-------------------

**Status code: 200**

OK

None

Example Requests
----------------

Updating the LTS configuration of a task

.. code-block::

   https://{endpoint}/v3/5237e10fe9aa4ad5b16b6a5245248314/jobs/1a3ce2ab-5f24-4322-8939-b9e0ef4jb2b3/lts-log-switch

   {
     "job" : {
       "log_group_id" : "dfc5d3ee-ca8d-44c6-81b0-28f6c843048b",
       "log_stream_id" : "f6774c34-73c0-4808-902e-952d83f4804b",
       "lts_enabled" : true
     }
   }

Example Responses
-----------------

None

Status Code
-----------

=========== ===========
Status Code Description
=========== ===========
200         OK
=========== ===========

For other statuses, see \ :ref:`Status Code <drs_api_0108>`.

Error Code
----------

For details, see :ref:`Error Code <drs_05_0004>`.
