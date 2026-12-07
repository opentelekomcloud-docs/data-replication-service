:original_name: drs_03_7622.html

.. _drs_03_7622:

Changing Specifications
=======================

Function
--------

This API is used to change the specifications of a DRS task after the task is created. This function is unavailable when the task is in the **Configuration** state.

URI
---

POST /v5/{project_id}/jobs/{job_id}/change-flavor

.. table:: **Table 1** Path parameters

   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                             |
   +=================+=================+=================+=========================================================================+
   | project_id      | Yes             | String          | Project ID of a tenant in a region.                                     |
   |                 |                 |                 |                                                                         |
   |                 |                 |                 | To obtain this value, see :ref:`Obtaining a Project ID <drs_api_0106>`. |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------+
   | job_id          | Yes             | String          | Task ID.                                                                |
   |                 |                 |                 |                                                                         |
   |                 |                 |                 | To obtain this value, see :ref:`Obtaining a Task ID <drs_api_0115>`.    |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+---------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                         |
   +==============+===========+========+=====================================================================+
   | Content-Type | Yes       | String | MIME type of the request body. **application/json** is recommended. |
   +--------------+-----------+--------+---------------------------------------------------------------------+
   | X-Auth-Token | Yes       | String | User token obtained from IAM.                                       |
   +--------------+-----------+--------+---------------------------------------------------------------------+

.. table:: **Table 3** Request body parameters

   +-----------------+-----------------+-----------------+----------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                    |
   +=================+=================+=================+================================================================+
   | spec_type       | Yes             | String          | **Definition**                                                 |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | Target specification type.                                     |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | **Constraints**                                                |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | Downgrading to small or micro specifications is not supported. |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | **Range**                                                      |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | -  **micro**: micro specifications                             |
   |                 |                 |                 | -  **small**: small specifications                             |
   |                 |                 |                 | -  **medium**: medium specifications                           |
   |                 |                 |                 | -  **high**: large specifications                              |
   |                 |                 |                 | -  **xlarge**: ultra-large specifications                      |
   |                 |                 |                 | -  **2xlarge**: macro specifications                           |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | **Default Value**                                              |
   |                 |                 |                 |                                                                |
   |                 |                 |                 | high                                                           |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 202**

.. table:: **Table 4** Response body parameters

   ========= ====== ===========
   Parameter Type   Description
   ========= ====== ===========
   id        String Task ID.
   ========= ====== ===========

**Status code: 400**

.. table:: **Table 5** Response body parameters

   +-----------------------+-----------------------+-------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                             |
   +=======================+=======================+=========================================================================+
   | error_code            | String                | **Definition**                                                          |
   |                       |                       |                                                                         |
   |                       |                       | Error code returned when an error occurs during task execution.         |
   |                       |                       |                                                                         |
   |                       |                       | **Constraints**                                                         |
   |                       |                       |                                                                         |
   |                       |                       | -  Minimum length: 10 characters                                        |
   |                       |                       | -  Maximum length: 12 characters                                        |
   |                       |                       |                                                                         |
   |                       |                       | **Range**                                                               |
   |                       |                       |                                                                         |
   |                       |                       | The format is DRS.XXXXXX.                                               |
   +-----------------------+-----------------------+-------------------------------------------------------------------------+
   | error_msg             | String                | **Definition**                                                          |
   |                       |                       |                                                                         |
   |                       |                       | Detailed error description returned when the task fails to be executed. |
   |                       |                       |                                                                         |
   |                       |                       | **Constraints**                                                         |
   |                       |                       |                                                                         |
   |                       |                       | -  Minimum length: 1 character                                          |
   |                       |                       | -  Maximum length: 512 characters                                       |
   +-----------------------+-----------------------+-------------------------------------------------------------------------+

Example Request
---------------

Changing specifications

.. code-block::

   https://{endpoint}/v5/5237e10fe9aa4ad5b16b6a5245248314/jobs/d27f6a81-7d6b-4d56-a184-7d30576jb201/change-flavor

   {
     "spec_type" : "high"
   }

Example Response
----------------

**Status code: 202**

Request body for changing specifications

.. code-block::

   {
     "id" : "0eacda0b-9422-4535-8b62-537d1833638b"
   }

**Status code: 400**

Bad Request

.. code-block::

   {
     "error_code" : "DRS.10000010",
     "error_msg" : "Job does not exist, please check job ID."
   }

Status Code
-----------

=========== ===========
Status Code Description
=========== ===========
202         OK
400         Bad Request
=========== ===========

For other statuses, see \ :ref:`Status Code <drs_api_0108>`.

Error Code
----------

For details, see :ref:`Error Code <drs_05_0004>`.
