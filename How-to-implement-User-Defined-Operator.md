Here is an example of implementing a user-defined operator.
Let us implement an operator namely 'project'.

First, define the 'opPlan' class as a logical operator.
```C++
#include <query/userDefinedOp.h>
#include <query/opPlan.h>

using namespace msdb::core;

namespace msdb
{
namespace op
{
class OP_DLL_API project_plan : public opPlan
{
public:
	project_plan();
	~project_plan();

public:
	virtual const char* name() override;
	virtual pAction makeAction() override;
};

```

Then, define the set of parameters. There can be multiple parameter sets. Here we defined a parameter set with two inputs: another operator plan and a list of strings.
```C++
#include <query/userDefinedOp.h>
#include <query/opParamSet.h>

using namespace msdb::core;

namespace msdb
{
namespace op
{
class OP_DLL_API project_pset : public opPlanParamSet
{
public:
	using containerType = std::vector<std::string>;
	using containerParamType = opParamStringList;

public:
	project_pset(parameters& pSet);
};
}}	// op // msdb
```

Now, we define opAction class as a physical operator.

```C++
#include <query/opAction.h>

using namespace msdb::core;

namespace msdb
{
namespace op
{
class project_action : public opAction
{
public:
	project_action();
	~project_action();

public:
	virtual const char* name() override;
	virtual pArray execute(std::vector<pArray>& inputArrays, pQuery qry) override;
};
}		// op
}		// msdb
```

Finally, we define the API function to use the operator directly own your project.
```C++
#include <query/userDefinedOp.h>
#include <query/operatorLibrary.h>
#include <api_cpp/cpp_operators.h>

using namespace msdb::core;

namespace msdb
{
namespace op
{
class projectOpr : public msdb::AFLOperator
{
public:
	projectOpr(Array arr, project_pset::containerType& params);
	projectOpr(std::shared_ptr<AFLOperator> qry, project_pset::containerType& params);

public:
	std::shared_ptr<core::opPlan> getPlan() override;
	std::string toString(int depth) override;

private:
	std::shared_ptr<AFLOperator> childQry_;
	std::shared_ptr<std::vector<std::string>> attrList_;
};
std::shared_ptr<projectOpr> OP_DLL_API Project(Array arr, project_pset::containerType& attrList);
std::shared_ptr<projectOpr> OP_DLL_API Project(std::shared_ptr<AFLOperator> qry, 
					       project_pset::containerType& attrList);
}}	// op // msdb
```
